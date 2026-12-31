# CREWS · 뉴스와 커뮤니티 분석 서버

축구팀과 관련된 뉴스와 커뮤니티 글을 수집해 감정을 분석하고, 팀별로 최근 글이나 긍정·부정 반응을 조회할 수 있게 만든 팀 프로젝트입니다.

[팀에서 개발한 분석 서버](https://github.com/Graduation-Project-Team1/Crews_ML)의 개인 사본입니다. 다른 팀원이 수집과 분석을 맡았고, 저는 [Spring 서버](https://github.com/JM-Na/crews_springserver)에서 팀 ID로 이 서버를 호출해 [앱](https://github.com/JM-Na/crews_react_native)에 결과를 전달하는 부분을 구현했습니다.

## 데이터가 앱에 전달되는 과정

1. [뉴스 수집기](crawler/news-pipe.py)와 [커뮤니티 수집기](crawler/dc-pipe.py)가 네이버 뉴스와 디시인사이드에서 글을 수집합니다. 텍스트를 분석한 결과와 원문 정보를 MongoDB에 저장합니다.
2. [FastAPI 서버](api_server/main.py)가 팀 ID에 해당하는 문서를 조회합니다. 전체 목록과 감정 점수로 나눈 목록은 조회 조건과 건수가 다릅니다.
3. [Spring의 OpenFeign 클라이언트](https://github.com/JM-Na/crews_springserver/blob/master/src/main/java/com/team1/finalproject/feign/TestFeignClient.java)가 용도에 맞는 API를 호출합니다.

## 조회 예시

| GET 경로 | 기준 |
| --- | --- |
| `/news/{team_id}` | 해당 팀의 뉴스 중 최신 5건까지 |
| `/news/positive/{team_id}` | 감정 점수 0.6 이상인 뉴스 중 최신 3건까지 |
| `/news/negative/{team_id}` | 감정 점수 −0.6 이하인 뉴스 중 최신 3건까지 |
| `/community/{team_id}` | 해당 팀의 커뮤니티 게시글 |
| `/community/positive/{team_id}`, `/community/negative/{team_id}` | 게시글 필터와 감정 점수를 함께 적용한 결과 |

뉴스와 커뮤니티 API는 MongoDB에 저장한 문서를 읽습니다. `/sns/{team_id}`, `/keywords/{team_id}`, `/opinion/{team_id}`는 API 소스에 포함된 예시 데이터를 반환합니다.

## 구성 요소

- **수집과 분석** · Python, BeautifulSoup, Transformers, KR-WordRank
- **저장과 조회** · MongoDB, FastAPI
- **요청 중계** · [Cloudflare Worker](crawler/worker.js)

당시 팀 개발 환경에 연결해 사용한 코드입니다. 실제 조회를 재현하려면 접근할 수 있는 별도 MongoDB와 팀 ID에 해당하는 문서가 필요합니다.

## About this fork

This is a personal copy of the CREWS team's sentiment analysis service. My contribution was the Spring integration. The mobile app requests team news and community posts through the Spring backend. The analysis service reads these from MongoDB and returns sample data for SNS, keywords and public opinion.
