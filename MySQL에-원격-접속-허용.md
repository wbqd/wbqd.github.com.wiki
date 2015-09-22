# Enable Remote Connection On MySQL

MySQL은 기본적으로 외부에서의 접속을 허용하지 않는다. MySQL은 모든 사용자 계정을 `mysql.user`라는 테이블에서 관리하는데 해당 테이블에서 각각의 계정의 외부 접속 혀용 여부를 알아볼 수 있다. 아래 쿼리를 실행해서 root 계정의 외부 접속 허용 여부를 확인해보자.

```sql
SELECT Host FROM mysql.user WHERE USER='root';
```

결과

```
+---------------------+
| Host                |
+---------------------+
| localhost           |
+---------------------+
```

MySQL 설치 후 아무런 설정을 하지 않았다면 위와 같은 결과가 출력될 것이다. 즉 root 계정은 로컬 접속만 가능하다. 하지만 우리는 보통 임의의 IP 대역에서 root 계정에 접속하고 싶어한다. Sequel Pro 같은 DB 관리 도구를 쓰려면 외부 접속은 필수적이까 말이다.

> root 계정의 외부 접속을 허용하는 것은 보안상 매우 위험하다. 이 문서에서는 편의상 root 계정으로 실습해보지만 실제 사용되는 DB의 경우 외부 접속을 허용할 계정은 매우 제한된 권한만을 부여하여 사용해야 한다.

모든 IP에서 접속하고 싶다면 아래의 쿼리문을 실행한다.

```sql
INSERT INTO mysql.user (host,USER,password) VALUES ('%','root',password('패스워드'));
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%';
FLUSH PRIVILEGES;
```

여기서 `'%'`가 와일드카드 문자로서 모든 IP에서 접속이 가능하게 해주는 역할을 한다.