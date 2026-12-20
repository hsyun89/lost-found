# 내꺼야: 분실물 찾기와 공매

잃어버린 물건을 찾고, 주인을 찾지 못한 유실물은 실시간 경매로 파는 웹 서비스입니다.
2019년 4인 팀 프로젝트입니다.

## 기능

- **유실물 검색**: 경찰청 습득물 약 7만 건을 품목·지역·습득 날짜·검색어로 찾고, 보관 장소를 지도(Leaflet, Google Geocoding)에 표시합니다.
  데이터는 공공데이터포털의 경찰청 습득물정보 조회 API에서 R 스크립트로 받아 DB에 넣었습니다.

![유실물 검색](docs/lost-search.png)

- **실시간 경매**: 관리자가 유실물을 경매에 올리면, 회원들이 WebSocket으로 실시간 입찰합니다.
  - 상품마다 경매방을 따로 두고, 입찰가를 같은 방의 모든 참가자에게 바로 보냅니다.
  - 마감 30초 안에 입찰이 들어오면 마감 시간을 10초 늘려 막판 입찰을 막습니다.
  - 마감 뒤에 들어온 입찰은 받지 않습니다.

![실시간 경매](docs/auction.png)

- **결제**: 낙찰자는 아임포트(iamport)로 결제합니다.
- **회원**: 회원가입, 로그인, 네이버 아이디로 로그인, 정보 수정·탈퇴.

## 기술

| 부분 | 사용한 것 |
|---|---|
| 백엔드 | Java, Spring MVC 5, MyBatis, Spring WebSocket |
| DB | MariaDB |
| 프론트 | JSP, jQuery, Bootstrap, Leaflet |
| 외부 API | 네이버 로그인, Google Geocoding, 아임포트 결제 |
| 데이터 수집 | 공공데이터포털 API를 R로 호출, Spring 스케줄러가 Rserve로 매일 실행, Hadoop HDFS 저장 (지금 코드에서는 주석 처리) |

## 코드 위치

| 파일 | 내용 |
|---|---|
| `src/main/java/my/spring/mine/handler/EchoHandler.java` | 경매 WebSocket: 경매방, 입찰 전파, 마감 연장 |
| `src/main/java/my/spring/mine/AuctionController.java` | 경매 목록·등록·결제 |
| `src/main/java/my/spring/mine/LostController.java` | 유실물 검색과 페이지 나누기 |
| `src/main/java/my/spring/mine/NaverLoginBO.java` | 네이버 아이디로 로그인 |
| `src/main/java/*Mapper.xml` | MyBatis SQL |
| `lostDB.sql` | 유실물 데이터(MariaDB 덤프) |

## 실행하려면

1. MariaDB에 `lostDB.sql`을 넣습니다.
2. `src/main/webapp/WEB-INF/spring/appServlet/servlet-context.xml`의 `YOUR_DB_USER`, `YOUR_DB_PASSWORD`를 내 DB 계정으로 바꿉니다.
3. `src/main/resources/config/config.properties`를 만들고 `naver.client_id`, `naver.client_secret`, `google.geo` 값을 넣습니다.
4. Tomcat에 올려 `/mine`으로 접속합니다.
