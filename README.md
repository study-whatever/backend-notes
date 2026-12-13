# backend-notes

백엔드 학습 노트. Kafka, 인증/인가, 동시성 제어, 에이전트 메모리 등 백엔드 시스템 설계에서 자주 마주치는 주제를 정리합니다.

- [Kafka KRaft와 ZooKeeper](kafka-kraft-zookeeper.md) — KRaft 도입 배경, 컨트롤러 쿼럼, Kafka 버전별 차이
- [분산 메시지 큐](distributed-message-queue.md) — 대규모 메시지 큐 설계, Kafka 구현 방식, 복제와 전달 보장, 학습 Q&A
- [AWS SQS](aws-sqs.md) — Standard와 FIFO, 메시지 생명주기, 멱등성, 운영 지표, Kafka와의 선택 기준
- [Kafka](kafka.md) — Apache Kafka 설계 정리 (저장 구조, Topic/Partition, 복제 등)
- [인증/인가 공부하기](auth.md) — 세션 vs JWT, OAuth 2.0, Refresh Token, PKCE
- [동시성](concurrency.md) — 멱등성(Stripe), Redis 분산 락(Redlock), LangGraph Double-texting, 대화형 에이전트의 그래프 실행 락 사례
- [Agent Memory](agent-memory.md) — LangGraph 단기/장기 기억과 Store, AgentCore 장기 메모리, LangMem, 인지 아키텍처(CoALA) 논문 정리
- [근접성 서비스](proximity-service.md) — 주변 식당 검색 설계: 지오해시 vs 쿼드트리, S2, 샤딩/레플리카, 캐시 전략
- [Lyft Redis Geospatial](lyft-redis-geospatial.md) — RedisConf17 Lyft 발표 정리: Nutcracker 샤딩, geohash 데이터 모델, Envoy Redis
- [주변 친구](nearby-friends.md) — 친구 위치 공유 설계: 웹소켓 + 레디스 Pub/Sub, 메시지 시스템 비교, 해시 링 기반 Pub/Sub 클러스터 샤딩, 지오해시 채널
- [지표 모니터링 및 경보 시스템](metrics-monitoring-alerting.md) — 시계열 DB 선택, 풀 vs 푸시 수집과 서비스 디스커버리, Kafka 기반 전송 파이프라인, 집계 지점, 저장 용량 최적화, 경보 시스템
- [Pull doesn't scale - or does it?](pull-doesnt-scale.md) — Prometheus 풀 방식 확장성 오해 정리, DigitalOcean 사례의 풀/푸시 수집, Pushgateway 사용 기준, Nagios·Datadog Q&A
- [광고 클릭 이벤트 집계](ad-click-event-aggregation.md) — RTB 클릭 집계 설계: 원시/집계 데이터 모델과 필터, 맵리듀스 집계 서비스, 카파 아키텍처와 재계산, 이벤트 시각·워터마크·윈도, exactly-once 오프셋 처리, 핫스팟, 조정
- [Apache Flink 개념과 성능 튜닝](flink-performance-tuning.md) — Flink 핵심 개념(상태, 워터마크, 체크포인트)과 용도, 광고 클릭 집계와의 연결, Table/SQL 성능 튜닝(MiniBatch, Local-Global, Split Distinct, MultiJoin, Delta Join)
- [Change Data Capture](change-data-capture.md) — Oracle9i CDC: publish/subscribe 모델, 동기 캡처 구성 요소, change table control column, 구독 절차와 subscription window, purge·export/import 주의사항
- [Ceph](ceph.md) — AWS에서 Ceph로 옮길 때 알아야 할 것: RADOS 구조(PG·CRUSH·MON/Paxos·복구·용량 한도·복제와 EC), RGW(S3) 연결·권한·멀티테넌시·라이프사이클·리샤딩·알림·멀티사이트, RBD(EBS), CephFS(EFS), Ceph-CSI, AWS 대비 달라지는 점
- [How we created a real-time Leaderboard for a million Users](realtime-leaderboard.md) — 실시간 리더보드 설계: MySQL 원본 + Redis Sorted Set(ZADD/ZREVRANGE/ZREVRANK), Hash로 사용자 정보 캐싱, 실시간 갱신 흐름
- [Books, an immutable double-entry accounting database service](square-books-ledger.md) — Square 원장 서비스 Books: 기존 정산 시스템 문제, 복식부기 book/journal entry 모델과 부호 해석, Spanner 스키마(shelf 멀티테넌시·UUID·interleave), append-only 불변성
