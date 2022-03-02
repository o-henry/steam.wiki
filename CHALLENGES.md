<samp>
DB Migration
</samp>

---

<samp>
파일 업로드
</samp>

---

<samp>
DTO
<br />
dto가 필요한 이유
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
핸드폰 / EMAIL  인증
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
COOKIE
</samp>

---
<samp>
업로드 / 다운로드 서버 분할하기
</samp>

---
<samp>
검색용 Nosql 또는 Redis 알아본 뒤 부하 테스트 해보기
</samp>

---

<samp>
ddd
</samp>