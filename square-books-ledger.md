# Books, an immutable double-entry accounting database service

> 원문: [Square The Corner — Łukasz Strzałkowski (2019-10-16)](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/)

**한 줄 요약:** Square는 정산 데이터를 복식부기(Double Entry Accounting) 모델로 다시 설계했다. Cloud Spanner 위에 append-only 원장 서비스 Books를 만들어 일관성과 확장성을 함께 얻었다.

---

## 1. 배경

- Square는 오프라인 가맹점(카페, 식당, 소매점)에 카드 리더기와 POS를 제공하는 결제 회사다. 카드 결제 대금을 대신 받아 두었다가 가맹점에 지급한다. 지금은 모회사 이름이 Block, Inc.로 바뀌었다.
- 결제 외에 Caviar(음식 배달), Capital(가맹점 대출), Cash App(송금) 같은 제품이 늘면서, 가맹점에 얼마를 지급할지 계산하는 **정산(settlement) 서비스**가 감당하기 어려울 만큼 복잡해졌다.
- 데이터 불일치가 가끔 생겨 고객 문의와 지급 지연으로 이어졌다.

### 목표
- 이동하는 모든 금액이 빠짐없이 기록되게 한다.
- 제품 팀마다 원장을 따로 만들지 않도록 공용 인프라로 제공한다.
- Google Cloud Spanner와 GKE로 전 세계 규모를 지원한다.

---

## 2. 기존 정산 시스템의 문제
![Pasted image 20261213211055.png](images/square-books-ledger/Pasted%20image%2020261213211055.png)

- 엔트리 테이블에 결제·환불을 쌓고, 정산이 끝난 행에 `payout_id`를 표시하는 단순한 구조였다.

| 문제 | 내용 |
|---|---|
| 잔액 계산 비용 | 지급할 때마다 가맹점별 group-by 집계가 필요했다. 하루 수백만 건 지급에서는 부담이 컸고, Capital 같은 제품은 결제 수에 비례해 엔트리를 더 만들었다 |
| 지급 분할 불가 | 결제와 지급이 다대일 관계라 결제 하나를 여러 번에 나눠 지급할 수 없었다. 위험한 가맹점의 $100,000 결제는 전부 막거나 전부 보내야 했다 |
| 일관성 보장 없음 | `payout_id`가 존재하는 payout을 가리키는지는 외래 키로 확인할 수 있지만, NULL로 바뀌는 것은 막을 수 없었다 |

#### payout_id 일관성 문제
- 정산 전 엔트리는 `payout_id`가 NULL이어야 하므로 이 컬럼은 NULL을 허용한다. 외래 키는 값이 있을 때만 검사하고 NULL은 검사하지 않는다.
- 그래서 위 그림의 102번 환불 행에서 `payout_id`가 NULL로 바뀌어도 DB는 받아들인다. 그러면 payout 5의 $82와 거기에 묶인 엔트리 합계 $180이 맞지 않게 된다.
- 이미 지급된 결제 행이 NULL로 바뀌면 그 행은 미정산으로 보여 다음 정산에서 다시 지급될 수 있다.
- "payout에 묶인 엔트리 합 = 실제 지급액" 같은 여러 행에 걸친 규칙은 외래 키나 CHECK 제약으로 표현할 수 없다.
- 복식부기 모델에서는 지급도 합이 0인 journal entry로 기록하고 기존 엔트리를 수정하지 않으므로 이런 불일치가 생기지 않는다.

#### 지급을 나눌 수 없던 이유
- 기존 테이블에서는 행 하나가 정산 단위였다. `payout_id` 칸에는 값이 하나만 들어가므로, 한 행은 "전부 지급됨" 아니면 "전부 미지급" 두 상태만 가진다.
- "100번 행 중 $50,000은 payout 5, 나머지는 대기" 같은 상태를 적을 칸이 없다. 지급액도 같은 `payout_id`가 붙은 행들의 합이라 항상 행 단위로만 만들어진다.
- 억지로 나누려면 결제 행을 두 행으로 쪼개 원래 결제 기록을 바꾸거나, 행별 배분 금액을 관리하는 테이블을 따로 만들어야 했다.

- 그 밖에 성장 과정에서 생긴 문제
  - SQL DB에 샤딩을 직접 붙여야 했고, 가맹점 간 금액 이동은 샤드 간 트랜잭션이 됐다.
  - "정산 불가" 엔트리를 표시하는 리스크 모델이 원장 위에 덧붙었다.
  - 실수로 데이터가 훼손되는 것을 막을 장치가 거의 없었다.

---

## 3. 요구 속성

| 속성 | 의미 |
|---|---|
| 유연성 | 복잡한 비즈니스 모델과 고객 관계를 모두 표현할 수 있어야 한다 |
| 일관성 | 말이 안 되는 상태(예: 지급 완료 엔트리는 $100인데 실제 지급은 $50)가 기록될 수 없어야 한다 |
| 확장성 | 계좌 하나의 처리량과 전체 저장량 모두 대규모를 감당해야 한다 |

---

## 4. 복식부기 모델

- 일관성 문제를 풀려고 오래 검증된 복식부기를 택했다.
- 복식부기는 무엇이 바뀌었는지뿐 아니라 **왜** 바뀌었는지도 함께 기록한다.
- 모든 트랜잭션(**journal entry**)은 합이 0이어야 한다. 한쪽에서 빠진 1센트는 다른 쪽에서 반드시 1센트 늘어난다.

### Book(장부)이란
- 돈이 머무는 상태 하나를 book 하나로 표현한다. journal entry는 금액을 한 상태에서 다른 상태로 옮긴다.
- book의 잔액은 그 book에 기록된 변화를 모두 더한 값이고, journal entry에 참여할 때만 바뀐다.

| book | 의미 |
|---|---|
| Payments | 결제로 들어온 돈 |
| Refunds | 환불로 나간 돈 |
| Pending Balance | 아직 가맹점에 보내지 않은 돈 |
| Payouts | 가맹점에 실제로 보낸 돈 |

- Books 전체가 "가맹점에 줄 돈"은 아니다. Books는 Square 입장에서 돈의 모든 상태 이동을 기록하는 장부이고, 가맹점에 지급할 대금은 그중 **Pending Balance의 잔액**이다. 지급이 끝나면 이 잔액은 0이 된다.
- Books는 지급 전용이 아닌 공용 원장이다. Capital 대출 같은 다른 제품도 shelf(테넌트)를 나눠 같은 방식으로 쓴다.

### 예시: 결제 2건, 환불 1건, 지급 1건
- 차변(debit)은 `+`, 대변(credit)은 `−`로 쓴다. 예시 데이터는 2장 그림의 기존 테이블과 같다.

| 단계 | journal entry | Payments | Refunds | Pending Balance | Payouts |
|---|---|---|---|---|---|
| 결제 1 | Payments +$100, Pending −$100 | +100 | | −100 | |
| 결제 2 | Payments +$80, Pending −$80 | +180 | | −180 | |
| 환불 | Refunds −$98, Pending +$98 | | −98 | −82 | |
| 지급 | Pending +$82, Payouts −$82 | | | 0 | −82 |

![square-books-money-flow.png](images/square-books-ledger/square-books-money-flow.png)

- 지급액은 Pending Balance 잔액 한 행만 읽으면 된다. 집계 쿼리가 필요 없다.
- 엔트리 단위에 묶이지 않으므로 지급을 원하는 금액으로 나눌 수 있다.

### 부호 해석
- 값은 장부를 기록하는 Square가 가진 가치를 뜻한다. 양수는 Square의 자산이고, 음수는 Square가 갚아야 하거나 잃은 가치다.
- 그래서 Pending Balance −$82는 Square가 가맹점에 $82를 빚지고 있다는 뜻이다.
- 표준 복식부기는 book 성격(debit-normal, credit-normal)에 따라 부호가 달라진다. Books는 단순하게 하려고 차변은 항상 양수, 대변은 항상 음수로 통일했다.

---

## 5. SQL 위에 복식부기 모델링하기

- 저장소는 Google Cloud Spanner다. 완전 관리형 글로벌 분산 SQL DB라 샤딩과 운영 부담이 없다.

### 핵심 테이블 3개

![square-books-schema.png](images/square-books-ledger/square-books-schema.png)

| 테이블 | 역할 |
|---|---|
| `books` | book 하나당 한 행. 현재 누적 합과 버전(참여 횟수)을 가진다 |
| `journal_entries` | 트랜잭션 하나당 한 행이 추가된다 |
| `book_entries` | journal entry가 book 하나에 남긴 변화. 금액과 함께 그 버전 시점의 누적 합을 남긴다 |

- journal entry는 거래 하나이고, book entry는 그 거래가 book 하나에 준 영향이다. 예를 들어 "결제 1" journal entry 하나에는 Payments +$100, Pending −$100 두 개의 book entry가 달리고, 둘의 합은 0이다.
- 둘이 1:1이 아닌 이유는 복식부기에서 돈은 한 book에서 빠지면 반드시 다른 book에 들어가기 때문이다. 합이 0이 되려면 거래 하나가 최소 두 book을 건드린다.
- 세 개 이상일 수도 있다. 예를 들어 $100 결제에서 수수료 $3을 뗀다면 Payments +$100, Pending −$97, 수수료 book −$3처럼 한 거래가 세 book에 나뉜다.
- 여러 book entry를 한 journal entry로 묶어 한 트랜잭션으로 기록하므로, 일부만 기록돼 합이 어긋나는 일이 없다.

![square-books-table-rows.png](images/square-books-ledger/square-books-table-rows.png)

- 테넌트를 나타내는 `shelves`가 더 있고, 모든 기본 키가 `shelf_id`로 시작한다.
- `book_version`은 book별로 1씩 늘어난다. 50번 참여한 book의 마지막 엔트리는 버전 50이다.
- 같은 book이 한 journal entry에 여러 번 나올 수 있다.

### 대규모 운영을 위한 추가 개념

| 개념 | 내용 |
|---|---|
| 멀티테넌시 | 사내 여러 서비스가 함께 쓰도록 테넌트를 **shelf**로 나눴다. 서로 워크로드를 방해하지 않게 보조 인덱스를 shelf로 네임스페이스화했다. 예: (`shelf_id`, `owner`, `book_id`) |
| UUID 키 | Spanner는 단조 증가 키에서 핫스팟이 생기므로 정수 ID를 UUID로 바꿨다 |
| 시간순 쓰기 분산 | `journal_entries`에 `cursor_shard` + `commit_time`을 둬서 시간순 데이터 쓰기를 분산했다 ([참고](https://cloud.google.com/blog/products/gcp/sharding-of-timestamp-ordered-data-in-cloud-spanner)) |
| interleave | book entry를 journal entry에 interleave해서 같은 위치에 저장했다 ([참고](https://cloud.google.com/spanner/docs/schema-and-data-model#creating_a_hierarchy_of_interleaved_tables)) |

#### 테이블 interleave
- Spanner에서 자식 테이블의 행을 부모 행 사이에 끼워 같은 위치에 저장하는 기능이다. 테이블을 미리 조인해 둔 것과 비슷하다.
- 자식 테이블의 기본 키는 부모 기본 키 컬럼을 같은 순서로 앞에 포함해야 한다. `book_entries`의 키가 (`shelf_id`, `journal_entry_id`, …)로 시작하는 이유다.
- 행은 기본 키 순서로 저장되므로 je-1, je-1의 book entry들, je-2, … 순으로 놓인다. 거래 하나와 그 book entry들이 같은 split에 들어가 함께 읽고 쓸 때 저장소 접근과 네트워크 비용이 줄어든다.
- `INTERLEAVE IN PARENT`는 부모 행이 있어야 자식 행을 넣을 수 있게 강제하고, `INTERLEAVE IN`은 같이 저장만 하고 이 관계는 강제하지 않는다.
- 계층은 최대 7단계이고, 한 번 정한 interleave는 되돌릴 수 없다.

- [스키마 설계 문서](https://cloud.google.com/spanner/docs/whitepapers/optimizing-schema-design)대로 맞추는 데 시행착오와 부하 테스트가 필요했지만, 이후에는 노드 추가만으로 수평 확장됐다.

---

## 6. 불변성

- 각 `book_entries` 행에 그 시점의 누적 합(`book_sum_to`, `book_sum_from`)을 같이 저장하므로, 지난 엔트리를 고칠 일이 없다. 그래서 `journal_entries`와 `book_entries`는 INSERT만 하는 append-only 테이블이다.
- UPDATE가 있는 테이블은 현재 누적 합과 버전을 들고 있는 `books`뿐이다.
- 덕분에 원장 자체가 모든 작업의 감사 로그(audit log)가 된다.

### 버그로 잘못된 금액 이동이 기록되면?
- 기존 데이터를 고치지 않고, 바로잡는 **새 엔트리**를 추가한다.
- 잔액은 맞게 돌아오고, 실수의 흔적은 남는다. 원문은 이를 버그가 아니라 기능이라고 표현한다.

![square-books-correction-entry.png](images/square-books-ledger/square-books-correction-entry.png)

---

## 7. 기존 문제는 어떻게 해결됐나

| 기존 문제 | 기존 방식 | Books |
|---|---|---|
| 잔액 계산 비용 | 지급할 때마다 가맹점의 엔트리를 `group by`로 더했다 | 트랜잭션마다 `books`의 누적 합이 함께 갱신되므로, 지급액은 Pending Balance 한 행만 읽으면 된다 |
| 지급 분할 불가 | 행 하나에 `payout_id`가 하나라 결제는 통째로 한 지급에만 들어갔다 | 결제 금액은 Pending Balance 잔액에 더해진다. 지급은 이 잔액에서 원하는 금액만 Payouts로 옮기는 journal entry라서, $100,000 중 $50,000만 보내고 나머지는 남겨둘 수 있다 |
| 일관성 보장 없음 | `payout_id` 표시 하나로 정산 여부를 관리했고, NULL로 바뀌어도 막을 수 없었다 | 고칠 수 있는 표시 컬럼이 없다. 정산 여부는 돈이 어느 book에 있는지로 드러나고, journal entry는 합이 0이어야만 기록된다 |
| 데이터 훼손 | UPDATE로 기존 행을 바꿀 수 있었다 | 엔트리 테이블은 INSERT만 한다. 실수도 정정 엔트리로 남는다 |
| 샤딩과 가맹점 간 이동 | 애플리케이션에서 직접 샤딩하고 샤드 간 트랜잭션을 처리했다 | Spanner가 데이터 분산과 분산 트랜잭션을 맡는다. 서로 다른 노드에 있는 book들도 journal entry 하나로 함께 기록된다 |

- 기존 방식은 정산 상태를 컬럼에 표시하고 그 표시를 믿는 구조였다. Books는 돈이 어느 book에 있는지를 기록하고, 합이 0이어야 하고 INSERT만 한다는 규칙으로 상태를 강제한다.

---

## 8. 결과

- 복식부기를 적용하면서 기존 단식부기(single entry) 데이터의 개선점을 많이 찾았다.
- Spanner와 Kubernetes 덕분에 애플리케이션 샤딩 없이 탄력적으로 확장된다.
- 글 작성 시점 기준 약 20TB를 3명이 개발·운영한다.
