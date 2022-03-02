<samp>
Migration
<br />
데이터베이스를 PostgreSQL에서 MySQL로 변경하기
<br />
* 클라이언트와의 인터페이스는 그대로 두고 구현부만 적합하게 변경
</samp>

---

<samp>
File Upload

<br/>

1. postgre 
2. s3
</samp>

---

<samp>
DTO
<br />
dto가 필요한 이유를 적용하는 코드 
</samp>

<br />
<br />

```ts
기존에 사용자명과 비밀번호를 통해서 login 하는 함수가 서비스 변경으로 인해 이메일을 추가로 입력해야 한다고 했을때,
컨트롤러의 로그인 메서드와 의존성 주입된 서비스 코드를 모두 변경해야 한다.

// controller..
login(username, password, ++email){
 return this.auth_service.login(username, password, ++email)
}

// service..
login(username, password, ++email) {
 //...
}

DTO를 활용하면 DTO 코드만 다루면 된다.

interface LoginDto {
 username: string
 password: string
 ++email: string
}


```

---

<samp>
핸드폰 인증
</samp>

---

<samp>
RBAC
<br />
ROLE 에 따른 CRUD 구현 
</samp>

---
<samp>
VERSIONING
</samp>

---
<samp>
EMAIL 인증
</samp>

---
<samp>
COOKIE
</samp>

---
<samp>
업로드 / 다운로드 서버 분할하기
</samp>
