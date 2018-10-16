# **REST_request**

>
Request clarification
>

- 1.Request Address

market price and transaction:`https://api.imx.com/`

- 2.Request Headers

| Method	| Headers|
| -------- | -------- |
| GET  |  `Content-Type:application/x-www-form-urlencoded`    |
| POST |  `Content-Type:application/json`   |
| PATCH |  `Content-Type:application/json`   |
| PUT |  `Content-Type:application/json`   |
- 3.All request parameter shall be encapsulated according to API introduction.
- 4.Submit API request with parameters encapsulated to the server via `POST`, `GET`, `PUT` or `PATCH`.
- 5.`https://imx.com` handles requests, returns to corresponding result of `JSON` format.
- 6.Please use `https` to request.
- 7.Support all trading pairs in trading, the updates of new coin should stay in sync with the website `https://imx.com`.