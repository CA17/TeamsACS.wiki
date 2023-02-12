```
system:
  appid: TeamsACS
  location: Asia/Shanghai
  workdir: /var/teamsacs
  debug: true

web:
  host: 0.0.0.0
  port: 2979
  tls_port: 2989
  secret: 9b6de5cc-0001-1203-1100-0f568ac7da37

database:
  type: postgres
  host: 127.0.0.1
  port: 5432
  name: teamsacs_v1
  user: postgres
  passwd: myroot
  max_conn: 100
  idle_conn: 10
  debug: false

tr069:
  host: 0.0.0.0
  port: 2999
  tls: false
  secret: 9b6de5cc-1q21-1203-xxtt-0f568ac9d237
  debug: true

mqtt:
  server: ""
  username: ""
  password: ""
  debug: false

```