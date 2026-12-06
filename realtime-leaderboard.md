# How we created a real-time Leaderboard for a million Users

> 원문: [Level Up Coding — Juan Manuel Villegas](https://levelup.gitconnected.com/how-we-created-a-real-time-leaderboard-for-a-million-users-555aaa3ccf7b)

**한 줄 요약:** 포인트 원본은 MySQL에 쌓고, 사용자별 총점은 Redis Sorted Set에 따로 유지해서 순위 조회와 갱신을 O(log N)으로 처리한다.

---

## 1. 배경

### 리더보드란
- 사용자가 앱에서 활동하면 포인트를 얻고, 그 포인트를 합산해 순위로 보여주는 시스템이다.
- 구조는 단순하지만 요구사항에 따라 복잡도가 크게 달라진다.

| 질문                               | 달라지는 것    |
| -------------------------------- | --------- |
| 개별 활동 기록이 필요한가, 총점만 필요한가         | 데이터 표현 방식 |
| 상위 10명만 보면 되는가, 모든 사용자의 순위가 필요한가 | 조회 방식     |
| 사용자가 적은가, 수백만 명인가                | 확장성       |

### 기존 시스템 (Rocket Languages)
- 온라인 언어 학습 서비스로, 코스 아래 챕터가 있고 챕터마다 연습문제가 있는 구조였다.
- 연습문제 풀이, 읽음 표시, 포럼 답변 같은 활동으로 포인트를 얻었다.
- 포인트는 이름 옆 배지, 리더보드 화면, 포럼 글 하단에 표시됐다.
- 리더보드 화면에서는 일·주·월 단위 기간 필터, 특정 사용자 검색, 로그인한 사용자의 순위 표시를 지원했다.
- 레거시 구현은 크론 잡이 주기적으로 중간 MySQL 테이블을 갱신하는 방식이었다.
  - 오류가 나기 쉽고, DB와 애플리케이션이 강하게 결합된다.
	  - 실시간이 아니어서 화면에 "정기적으로 갱신됨"이라는 문구를 띄웠다.

### 과제
- 기본 요구는 레거시 리더보드를 Laravel 기반 새 코드베이스로 옮기는 것이었다. 기능은 그대로 두고, 스키마가 바뀌더라도 기존 데이터는 이관해야 했다.
- 팀은 여기에 **실시간 반영**이라는 목표를 스스로 추가했다. 사용자 수와 관계없이, 기간별·카테고리별 리더보드 모두 실시간이어야 했다.

---

## 2. 문제

- 데이터 구조 자체는 단순하다. 포인트를 얻을 때마다 Points 테이블에 한 행을 추가하면 된다.

```
<Int> user_id, <Int> amount, <Timestamp> created_at
```

- 이번 달 총점은 다음처럼 구할 수 있다.

```sql
select sum(amount) from Points where user_id = ? and created_at >= "2020-03-01"
```

- 하지만 테이블이 1억 행이고 하루 10만 행씩 늘어나면, 인덱스를 추가하거나 서버를 키워도 이 집계 쿼리는 금방 쓸 수 없게 된다.
- SQL DB는 일관성 유지, 스키마 설계, 리포트 생성에는 강하지만 대량 데이터를 매번 집계하는 데는 느리다.

### 핵심 요구사항

| 구분 | 요구 |
|---|---|
| 확장성 | 수백만 사용자 규모에서도 리더보드를 제공해야 한다 |
| 빠른 쓰기 | 하루 수천 건 이상(이 사례는 약 15만 건) 쌓이는 포인트를 빠르게 기록해야 한다 |
| 빠른 읽기 | 리더보드를 실시간으로 조회할 수 있어야 한다 |

팀이 추가로 세운 목표는 다음과 같다.
- 어떤 사용자든 순위와 점수를 언제든 조회할 수 있어야 한다.
- 상위 N명뿐 아니라 리더보드의 임의 구간을 조회할 수 있어야 한다.
- 조회는 1초 이내, 작은 테이블에서 한 행을 읽는 것만큼 빨라야 한다.

---

## 3. 해결

- Redis와 MySQL을 썼지만, 필요한 자료구조만 제공한다면 다른 캐시 시스템과 영구 저장소 조합도 가능하다.
- 접근 순서는 가장 단순한 영구 저장소부터 만들고, 그 위에 빠른 읽기용 구조를 더하는 식이다.

### 3.1 영구 저장소 (MySQL)
- 포인트는 중요한 데이터이므로 일관되게 저장되고 읽기·쓰기가 검증된 DB에 둔다. SQL과 NoSQL 모두 가능하지만, 저자가 경험이 많은 SQL을 골랐다.

```sql
CREATE TABLE `user_points` (
 `id` int(10) unsigned NOT NULL,
 `user_id` int(11) NOT NULL,
 `amount` int(11) NOT NULL,
 `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=MyISAM DEFAULT CHARSET=utf8;
```

- 필요하면 `user_id`, `created_at`에 인덱스를 건다. 실제 구현에는 포인트 출처를 나타내는 컬럼도 있었다.
- 사용자가 활동할 때마다 이 테이블에 행을 추가한다.

### 3.2 빠른 읽기용 보조 자료구조
- Points 테이블은 계속 원본(source of truth)으로 두고, 그 내용을 요약해 다르게 조직한 별도 자료구조로 조회한다.

#### Redis 자료구조

| 자료구조 | 특징 | 리더보드에서의 역할 |
|---|---|---|
| Sorted Set | 고유한 문자열 member와 숫자 score를 짝지어 score 순으로 정렬해 둔다. 대부분의 연산이 O(log N)이다. | member = `user_id`, score = 총점 |
| Hash | 필드를 알면 값 조회·존재 확인·삽입이 모두 O(1)이다. | 사용자 표시 정보 캐시 |

- Redis는 RAM에서 동작해서 읽기·쓰기가 빠르지만, 메모리가 한정돼 있으므로 저장하는 값은 최소한으로 유지해야 한다.

#### 초기 적재
- MySQL에서 전체를 집계하는 일은 매번 할 수는 없지만, 한 번은 할 수 있다.

1. MySQL에서 사용자별 총점을 집계한다.
2. 결과를 `ZADD`로 Sorted Set에 넣는다. `ZADD`는 Sorted Set 이름, score, member를 받고 O(log N)에 실행된다.

```sql
select user_id, sum(amount) as score from user_points group by user_id order by score desc
```

```
// $rows에 위 쿼리 결과가 들어 있다고 가정
foreach ($row in $rows)
  storeInLeaderboard($row->user_id, $row->score);
endforeach

function storeInLeaderboard(userId, score) {
  $redisLibrary->zadd("leaderboard", score, userId)
}
```

#### 조회

| 명령 | 용도 | 복잡도 |
|---|---|---|
| `ZREVRANGE leaderboard 0 9 WITHSCORES` | 점수가 높은 순으로 상위 10명 조회 | O(log N + M) |
| `ZREVRANK leaderboard {userId}` | 특정 사용자의 순위 조회 | O(log N) |

- `ZRANGE`는 낮은 점수부터, `ZREVRANGE`는 높은 점수부터 가져온다. 리더보드에는 `ZREVRANGE`가 맞다.
- N은 전체 원소 수, M은 반환할 원소 수다. 상위 10명이나 특정 사용자 주변처럼 작은 범위만 읽으므로 M은 무시할 만하다. M이 아주 커지면 실행 시간이 선형에 가까워진다.
- 시작·끝 인덱스만 바꾸면 리더보드의 어느 구간이든 같은 비용으로 조회할 수 있다.
- `WITHSCORES` 결과는 member와 score가 한 줄씩 번갈아 나온다. 예를 들어 1번 줄이 `"11"`, 2번 줄이 `"190"`이면 11번 사용자가 190점이라는 뜻이다.
- `ZREVRANK`로 어떤 사용자의 순위든 로그 시간에 구할 수 있어서, "로그인한 사용자의 순위 항상 표시" 요구를 해결한다. 원문은 점수를 반환한다고 썼지만 실제 반환값은 0부터 시작하는 순위이고, 점수는 `ZSCORE`로 조회한다.
- 이름이나 수강 중인 코스 같은 표시용 정보는 `user_id`로 MySQL Users 테이블을 조회한다. PK 조회라 충분히 빠르다.

### 3.3 사용자 정보 캐싱 (Hash)
- 표시 정보를 얻는 데 여러 테이블 조인이 필요하면 MySQL 조회도 느려질 수 있어서, 이런 정보를 Hash에 캐시한다.
- 다만 Hash는 메모리를 많이 쓰므로 전체 사용자를 넣지는 않는다.
- 이 사례에서는 리더보드가 기본으로 상위 20명만 보여주므로, 그 사용자들의 정보만 Hash에 미리 넣어 두었다. 새로 상위 20위에 들어온 사용자가 생기면 그때 정보를 추가한다.

### 3.4 실시간 갱신
- 초기 적재 이후에는 사용자가 포인트를 얻을 때마다 Sorted Set도 함께 갱신하는 것이 핵심이다.
- 가장 단순한 구현은 Points 테이블에 행을 추가할 때마다 `ZADD`를 호출하는 것이다. `ZADD`는 score를 덮어쓰므로, 기존 점수에 더하려면 `ZINCRBY`를 쓴다.
- 데이터 유입이 아주 많다면 버퍼를 두어 Redis 쓰기 횟수를 줄일 수도 있다. 다만 이 사례에서는 꽤 많은 데이터를 처리했는데도 버퍼가 필요하지 않았다.

#### 예시: 대전 게임 리더보드
- 원문은 Age of Empires 게임을 예로 전체 구성을 그림으로 보여준다.

```mermaid
flowchart LR
    App[애플리케이션]
    App -->|"사용자 1이 10점 획득"| Earn[포인트 기록]
    Earn -->|"INSERT INTO Points ..."| MySQL[(MySQL<br/>영구 저장소)]
    Earn -->|"ZADD scores 10 '1'<br/>O(log N)"| ZSet[(Redis<br/>Sorted Set)]
    App -->|"리더보드 새로고침"| Refresh[조회]
    Refresh -->|"ZREVRANGE scores 0 5<br/>O(log N + M)"| ZSet
    Refresh -->|"HGETALL playersData {playerId}<br/>O(N)"| Hash[(Redis<br/>Hash)]
```

| 흐름 | 동작 | 복잡도 |
|---|---|---|
| 포인트 획득 | MySQL Points 테이블에 행을 추가하고, 같은 시점에 Sorted Set 점수도 갱신한다 (`ZADD scores 10 "1"`). | O(log N) |
| 리더보드 새로고침 | `ZREVRANGE scores 0 5`로 상위 6명의 `<userId, score>` 목록을 순서대로 가져온다. | O(log N + M) |
| 표시 정보 조회 | 목록의 각 사용자마다 `HGETALL playersData {playerId}`로 이름, 문명 문장, 시대 진행 상황 같은 나머지 정보를 Hash에서 가져온다. | O(N), N은 Hash 필드 수 |

- 그림 속 게임 화면 왼쪽의 숫자는 순위가 아니라 플레이어가 고른 색상 번호다.
- 이런 게임에서는 한 판(평균 40분) 내내 포인트가 계속 쌓인다.
- 플레이어 수 N은 작으므로 Sorted Set 조회는 매우 빠르다.
- 반면 Points 테이블에 들어오는 행은 매우 많아서, MySQL로 리더보드를 다시 계산하는 것은 불가능하다.

---

## 4. 정리
- 해법이 단순한 문제도 데이터가 커지면 모든 단계를 신경 써서 설계해야 한다.
- 읽기는 빨라야 하고, 유입량이 많으면 쓰기도 빨라야 한다. 동시에 데이터 일관성을 지켜야 한다. 아무리 빨라도 일관성이 없으면 쓸모가 없다.
- 핵심은 영구 저장소를 뒷받침하는 그림자(shadow) 자료구조로 Sorted Set을 둔 것이다. Redis가 아니라 다른 라이브러리나 직접 구현한 Sorted Set이어도 같은 이점을 얻을 수 있다.
