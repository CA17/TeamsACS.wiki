TeamsACS API authentication uses a JWT mechanism and requires an authentication token obtained through the token api

> Note that nbi_url is a combination of your teamsacs server address and nbi port, which defaults to http://127.0.0.1:1979 for local testing.

```
POST http://{{nbi_url}}/nbi/token
Content-Type: application/x-www-form-urlencoded

{
  "username":"admin",
  "apisecret":"5f9ed59a-0704-50ed-a7ea-5e97-8a317c10"
}
```

Request results

```
POST http://127.0.0.1:1979/nbi/token

HTTP/1.1 200 OK
Content-Type: application/json; charset=UTF-8
Vary: Accept-Encoding
Date: Sun, 08 Nov 2020 09:14:20 GMT

{
  "code": 0,
  "msgtype": "info",
  "msg": "Operation Success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2MDUwODYwNjAsImx2bCI6ImFkbWluIiwidWlkIjoiNWY5ZWM2MjAtYmFkOS01MWQ3LWEwNjItZTZhYy0wMGYwZmE2cyIsInVzciI6ImFkbWluIn0.4sAIPoH6ZYy8V1uEMyRGRvgMjVHyt9E7PUsTOuP6mPY"
  }
}


```

When calling other APIs that require authentication, add the following information to the request header

```
authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE2MDUwODYwNjAsImx2bCI6ImFkbWluIiwidWlkIjoiNWY5ZWM2MjAtYmFkOS01MWQ3LWEwNjItZTZhYy0wMGYwZmE2cyIsInVzciI6ImFkbWluIn0.4sAIPoH6ZYy8V1uEMyRGRvgMjVHyt9E7PUsTOuP6mPY
```


