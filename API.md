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
 id: "blahblah",
 password: "1q2w3e4r!Q2#",
 age: 30,
 email: "test@gmail.com",
 phone: "010-0000-0000",
 certi_status: 1 
}
```

<samp>
Response
</samp>

```js
SUCCESS 201 CREATED 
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
SUCCESS 201 CREATED { 
  "token": "eyJhbGci.efesffsfgse.asegasgas" 
}
```

---


#### ONE USER INFO

```http
GET /v1/users/:id
```
<samp>
Request
</samp>

```js
{
 id: "blahblah",
 token: 'eyJhbGci.efesffsfgse.asegasgas'
}
```

<samp>
Response
</samp>

```js
SUCCESS 200 OK {
    "username": "TomH",
    "age": 22,
    "email": "alphabet@gmail.com",
    "phone": "010-0000-0000"
}
```

---

#### ALL USER INFO

```http
GET /v1/users
```

<samp>
Request
</samp>

```js
{
 id: "blahblah",
 role: "admin",
 token: 'eyJhbGci.efesffsfgse.asegasgas'
}
```

<samp>
Response
</samp>

```js
SUCCESS 200 OK [
 {
    "username": "TomH",
    "age": 22,
    "email": "alphabet@gmail.com",
    "phone": "010-0000-0000" 
 },
 // ... 
]
```


---

## GAME

#### ALL GAME INFO

```http
GET /v1/games
```

<samp>
Response
</samp>

```js
SUCCESS 200 OK [
 {
    "gamename": "pokemon",
    "price": 35000,
    "rate": 4.5,
    "url": "www.youtube.com",
    "publisher": "nintendo",
    "created_at": "2022-02-02",
    "updated_at": "2022-02-28"
 },
 // ...
]
```


---

#### UPLOAD GAME

```http
POST /v1/games
```

<samp>
Request
</samp>

```js
{
  "gamename": "pokemon",
  "price": 35000,
  "rate": 4.5,
  "url": "www.youtube.com",
  "role": "publisher",
  "token": 'eyJhbGci.efesffsfgse.asegasgas',
  "file": File
}
```

<samp>
Response
</samp>

```js
SUCCESS 201 CREATED 
```


---

## BAN

#### BAN USER

```http
POST /v1/bans/:id
```

<samp>
Request
</samp>

```js
{
 id: "blahblah",
 role: "admin",
 token: 'eyJhbGci.efesffsfgse.asegasgas'
}
```

<samp>
Response
</samp>

```js
SUCCESS 200 OK {
    "username": "blahblah",
    "status": "ban"
}
```