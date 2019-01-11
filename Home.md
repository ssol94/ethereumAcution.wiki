Web Server : Node.js
DB Server : Redis

* Redis 정리 *
zadd key 숫자
zrange key 0 -1 withscores
zrevrange key 0 -1 withscores

- redis는 key활용이 관건 

* 실행방법 *
forever start app.js
forever list => pid 확인
forever stop pid

* Server 접속방법 *
redis-cli

