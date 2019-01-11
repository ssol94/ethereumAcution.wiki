Web Server : Node.js
DB Server : Redis

1. Redis 정리 
- zadd key 숫자
- zrange key 0 -1 withscores
- zrevrange key 0 -1 withscores

- redis는 key활용이 관건 

2. 실행방법 
- forever start app.js
- forever list => pid 확인
- forever stop pid

3. Server 접속방법
- redis-cli

4. 폴더구조
- app.js => 최초실행되는 파일
- views 폴더 => ejs파일 모음
- routes 폴더 => main.js만 사용함.




