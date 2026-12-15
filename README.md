# BoardSearchElk

게시판 서비스의 글을 **CDC(Change Data Capture)** 로 잡아 Elasticsearch에 옮기고, 검색 서비스가 Elasticsearch에서 전문 검색을 하도록 나눈 예제입니다.
게시판 서비스는 PostgreSQL에 글을 쓰기만 하고 검색 쪽을 전혀 모릅니다. 검색 인덱스는 DB의 변경 로그(WAL)를 따라 자동으로 갱신됩니다.

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Debezium](https://img.shields.io/badge/Debezium-2.1-91D443)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-7.17-005571?logo=elasticsearch&logoColor=white)
![Logstash](https://img.shields.io/badge/Logstash-005571?logo=logstash&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?logo=kibana&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white)

> 2026년 3월에 만들었습니다. 저장소 이름의 ELK는 Elasticsearch · Logstash · Kibana입니다.

<br>

## 목차

- [한눈에 보기](#한눈에-보기)
- [왜 CDC인가](#왜-cdc인가)
- [구성 요소](#구성-요소)
- [기술 스택](#기술-스택)
- [실행 방법](#실행-방법)
- [API](#api)

<br>

## 한눈에 보기

<p align="center">
  <img src="docs/images/overview.png" alt="쓰기: board-service → PostgreSQL WAL → Debezium → Kafka(cdc.public.posts) → Logstash → Elasticsearch(posts) / 읽기: search-service → Elasticsearch, Kibana" width="100%">
</p>

<br>

## 왜 CDC인가

글을 저장할 때 서비스 코드에서 DB와 Elasticsearch에 **둘 다 직접 쓰면(이중 쓰기)** 다음 문제가 생깁니다.

- DB 저장은 성공했는데 Elasticsearch 저장이 실패하면 두 저장소의 데이터가 어긋납니다.
- 두 저장을 하나의 트랜잭션으로 묶을 수 없어서, 롤백과 재시도를 서비스가 직접 떠안아야 합니다.
- 게시판 서비스가 검색 인프라에 묶여, 검색 쪽이 바뀔 때마다 게시판 코드도 고쳐야 합니다.

CDC를 쓰면 **DB에 커밋된 변경만** WAL을 통해 흘러가므로, 검색 인덱스는 DB를 기준으로 결국 같아집니다(최종 일관성). 게시판 서비스는 DB에만 쓰면 되고, 검색 쪽 구성은 게시판 코드와 상관없이 바꿀 수 있습니다.

<br>

## 구성 요소

1. **board-service** (Spring Boot, JPA): 게시글 CRUD API. PostgreSQL의 `posts` 테이블에 씁니다.
2. **PostgreSQL**: `wal_level=logical`로 띄워 변경 로그를 외부에서 읽을 수 있게 합니다.
3. **Debezium** (Kafka Connect): WAL을 읽어 행 단위 변경 이벤트를 Kafka 토픽 `cdc.public.posts`로 보냅니다.
4. **Logstash**: 토픽을 구독합니다. 이벤트의 `op` 값이 생성(`c`), 수정(`u`), 스냅샷 읽기(`r`)이면 `after` 값으로 문서를 upsert하고, 삭제(`d`)이면 `before.id`로 문서를 지웁니다. 설정은 [logstash/pipeline/logstash.conf](logstash/pipeline/logstash.conf)에 있습니다.
5. **Elasticsearch**: `posts` 인덱스에 문서를 저장합니다. 문서 ID를 게시글 ID로 맞춰 두었기 때문에 같은 이벤트가 두 번 와도 결과가 같습니다.
6. **search-service** (Spring Data Elasticsearch): 제목·내용·작성자에서 키워드를 찾는 검색 API.
7. **Kibana**: 인덱스 내용을 눈으로 확인할 때 씁니다.

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 서비스 | Java 17, Spring Boot 3.5, Spring Data JPA, Spring Data Elasticsearch, Gradle 멀티 모듈 |
| 이미지 빌드 | Jib (Dockerfile 없이 로컬 Docker에 이미지 생성) |
| 데이터 | PostgreSQL 15, Kafka 7.3 (Confluent), Debezium 2.1 |
| 검색 | Elasticsearch 7.17, Logstash 7.17, Kibana 7.17 |

<br>

## 실행 방법

### 1. 서비스 이미지 빌드

```bash
./gradlew jibDockerBuild
```

`board-service:latest`와 `search-service:latest` 이미지가 로컬 Docker에 만들어집니다.

### 2. 전체 기동

```bash
docker compose up -d
```

### 3. Debezium 커넥터 등록 (처음 한 번)

Kafka Connect(`localhost:8083`)가 뜬 뒤에 실행합니다. 접속 정보는 `docker-compose.yml`의 로컬 개발용 값과 맞춰 두었습니다.

```bash
curl -i -X POST -H "Accept:application/json" -H "Content-Type:application/json" \
localhost:8083/connectors/ -d '{
  "name": "board-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres-db",
    "database.port": "5432",
    "database.user": "dev_user",
    "database.password": "dev_password",
    "database.dbname": "board_db",
    "database.server.name": "asgard",
    "table.include.list": "public.posts",
    "plugin.name": "pgoutput",
    "topic.prefix": "cdc"
  }
}'
```

등록이 됐는지 확인합니다.

```bash
curl localhost:8083/connectors                         # ["board-connector"]
curl localhost:8083/connectors/board-connector/status  # "state": "RUNNING"
```

### 4. 글을 쓰고 검색하기

```bash
# 게시글 작성 (board-service)
curl -X POST localhost:8080/api/posts -H "Content-Type: application/json" \
  -d '{"title":"CDC 테스트","content":"Debezium으로 옮겨진 글","author":"tester"}'

# 검색 (search-service)
curl "localhost:8089/api/search?keyword=Debezium"
```

글을 수정하거나 삭제한 뒤 다시 검색하면, 검색 결과에도 그대로 반영되는 것을 볼 수 있습니다. Kibana(`localhost:5601`)에서 `posts` 인덱스를 직접 볼 수도 있습니다.

<br>

## API

| 서비스 | 메서드 | 경로 | 설명 |
|---|---|---|---|
| board-service | POST | `/api/posts` | 게시글 작성 |
| board-service | GET | `/api/posts` | 전체 조회 (최신순) |
| board-service | GET | `/api/posts/{id}` | 단건 조회 |
| board-service | PUT | `/api/posts/{id}` | 수정 |
| board-service | DELETE | `/api/posts/{id}` | 삭제 |
| search-service | GET | `/api/search?keyword=` | 제목·내용·작성자 검색 |
