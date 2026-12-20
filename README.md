# It's Mine (내꺼야): Lost Item Search and Auctions

A web service for finding lost items, which also sells unclaimed items in live auctions.
A 2019 team project with four members.

## Features

- **Lost item search**: Search about 70,000 items found and handed in to the Korean National Police Agency by category, area, date found and keyword, with the storage location shown on a map (Leaflet, Google Geocoding).
  The data came from the police found-items API on the Korean public data portal (data.go.kr), fetched with an R script and loaded into the DB.

![Lost item search](docs/lost-search.png)

- **Live auctions**: An admin puts an unclaimed item up for auction, and members bid in real time over WebSocket.
  - Each item has its own auction room, and every bid is sent to all participants in that room at once.
  - A bid in the last 30 seconds extends the deadline by 10 seconds, to prevent last-second sniping.
  - Bids after the deadline are rejected.

![Live auction](docs/auction.png)

- **Payment**: The winning bidder pays through iamport.
- **Members**: Sign-up, sign-in, sign-in with Naver, profile editing and account deletion.

## Tech

| Part | Used |
|---|---|
| Back end | Java, Spring MVC 5, MyBatis, Spring WebSocket |
| DB | MariaDB |
| Front end | JSP, jQuery, Bootstrap, Leaflet |
| External APIs | Naver Login, Google Geocoding, iamport payments |
| Data collection | Public data API called from R, run daily by a Spring scheduler through Rserve, stored in Hadoop HDFS (commented out in the current code) |

## Where the code is

| File | Contents |
|---|---|
| `src/main/java/my/spring/mine/handler/EchoHandler.java` | Auction WebSocket: rooms, bid broadcast, deadline extension |
| `src/main/java/my/spring/mine/AuctionController.java` | Auction list, listing an item, payment |
| `src/main/java/my/spring/mine/LostController.java` | Lost item search and pagination |
| `src/main/java/my/spring/mine/NaverLoginBO.java` | Sign-in with Naver |
| `src/main/java/*Mapper.xml` | MyBatis SQL |
| `lostDB.sql` | Lost item data (MariaDB dump) |

## Running it

1. Load `lostDB.sql` into MariaDB.
2. Replace `YOUR_DB_USER` and `YOUR_DB_PASSWORD` in `src/main/webapp/WEB-INF/spring/appServlet/servlet-context.xml` with your DB account.
3. Create `src/main/resources/config/config.properties` and set `naver.client_id`, `naver.client_secret` and `google.geo`.
4. Deploy to Tomcat and open `/mine`.
