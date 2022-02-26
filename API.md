## USER

#### SIGN UP

```http
POST /v1/users/signup
```

<samp>
Request
</samp>

```js
{
 id: "blahblah"
 password: "1q2w3e4r!Q2#",
 age: 30
 email: "test@gmail.com"
 phone: "010-0000-0000"
 certi_status: 1 
}
```

<samp>
Response
</samp>

```js
SUCCESS { 
  "code": 201, 
  "message": "success"
}
```
---

#### LOGIN

```http
POST /v1/users/login
```
<samp>
Request
</samp>

```js
{
 id: "blahblah"
 password: "1q2w3e4r!Q2#",
}
```

<samp>
Response
</samp>

```js
SUCCESS { 
  "code": 201, 
  "accessToken": "eyJhbGci.efesffsfgse.asegasgas" 
}
```

---


#### USER INFO

```http
GET /v1/users/:id
```
<samp>
Request
</samp>

```js
{
 id: "blahblah"
}
```

<samp>
Response
</samp>

```js
SUCCESS { 
  "age": 30,  
  "email": "test@gmail.com",
  "phone": "010-0000-0000" 
}
```



---

## PUBLISHER

