# API

### Intro

Node.js의 서버가 켜져 있는 상황에서 React-Native가 get, post 등의 http 메소드로 서버에게 요청을 보내면 Node.js는 React-Native가 보낸 요청에 따라 알맞은 핸들링을 한다.

### 1. 계정

#### 1-1. 회원가입

- **URL** : /account/signup
- **METHOD** : /POST
- **REQUEST BODY** :

```
{
    "name" : "파람",
    "email":"param@ajou.ac.kr",
    "password":"@2345reqw"
}
```

- **RETURN** :

성공

```
{
    "status": "SUCCESS",
    "message": "회원가입이 성공적으로 완료되었습니다",
    "data": {
        "_id": "6127d6d04850b74aacbb781e",
        "name": "파람",
        "email": "param@ajou.ac.kr",
        "password": "$2b$10$Li4vEUF6ghLMR4OLseVhOOTt2YYrL6Y64.KEXh41TL9cgALkXfOg6",
        "__v": 0
    }
}
```

실패

1. name, email, password 중 한 개라도 비어있을 경우

```
{
    "status": "FAILED",
    "message": "빈 문자열입니다.",
}
```

2. 닉네임 양식에 맞지 않을 경우

```
{
    "status": "FAILED",
    "message": "영어, 한글, 숫자만 허용하며, 2자 이상 8자 이내여야 합니다.",
}
```

3. 이메일 양식에 맞지 않을 경우

```
{
    "status": "FAILED",
    "message": "올바르지 않은 양식입니다.",
}
```

4. 비밀번호 양식에 맞지 않을 경우

```
{
    "status": "FAILED",
    "message": "영어, 숫자, 특수문자 혼용 8자 이상이어야 합니다.",
}
```

5. 이미 가입된 사용자인 경우

```
{
    "status": "FAILED",
    "message": "이미 가입된 사용자입니다.",
}
```

6. 기타

```
{
    "status": "FAILED",
    "message": "(기타 동작) 중 에러가 발생하였습니다.",
}
```

#### 1-2. 로컬로그인

- **URL** : /account/signin
- **METHOD** : /POST
- **REQUEST BODY** :

```
{
    "email":"param@ajou.ac.kr",
    "password":"@2345reqw"
}
```

- **RETURN** :

성공

```
{
    "status": "SUCCESS",
    "message": "로그인에 성공했습니다.",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI2MTI4OWU3ZjU0ZTk2Zjc3ZDRlMWE4YzciLCJuYW1lIjoi7YyM656MIiwiaWF0IjoxNjMwMTQwODExLCJleHAiOjE2MzEzNTA0MTEsInN1YiI6InVzZXJJbmZvIn0.9-oj74u01SFFhxQW7DtCi0qsP2ST5uX3neFqBy4GVsY"
}
```

실패

1. name, email, password 중 한 개라도 비어있을 경우

```
{
    "status": "FAILED",
    "message": "빈 문자열입니다.",
}
```

2. 이메일은 있으나 비밀번호가 일치하지 않는 경우

```
{
    "status": "FAILED",
    "message": "올바르지 않은 비밀번호입니다.",
}
```

3. 해당 이메일 유저가 존재하지 않을 경우

```
{
    "status": "FAILED",
    "message": "가입하지 않은 사용자입니다.",
}
```

4. 기타

```
{
    "status": "FAILED",
    "message": "(기타 동작) 중 에러가 발생하였습니다.",
}
```

</br>

#### 1-3. 중복확인

##### 1-3-1. 이메일 체크

- **URL** : /account/checkEmail
- **METHOD** : /POST
- **REQUEST BODY** :

```
{
    "email":"param@ajou.ac.kr"
}
```

- **RETURN** :

성공

```
{
    "status": "SUCCESS",
    "message": "사용가능한 이메일입니다."
}
```

실패

```
{
    "status": "FAILED",
    "message": "이미 가입된 이메일입니다."
}
```

##### 1-3-2. 닉네임 체크

- **URL** : /account/checkName
- **METHOD** : /POST
- **REQUEST BODY** :

```
{
    "name":"maxcha98@ajou.ac.kr"
}
```

- **RETURN** :

성공

```
{
    "status": "SUCCESS",
    "message": "사용가능한 닉네임입니다."
}
```

실패

```
{
    "status": "FAILED",
    "message": "이미 사용중인 닉네임입니다."
}
```
#### 1-4. 토큰 재발행

- **URL** : /account/regenerateToken
- **METHOD** : /GET
- **HEADERS** :

```
{
    "x-access-token" : "만료되지 않은 jwt 토큰"
}
```

- **RETURN** :

성공

```
{
    "status": "SUCCESS",
    "message": "토큰을 재발행하였습니다.",
    "accessToken": "eyJhbGndhSTHK50"
}
```
#### 1-5. 이메일 인증

- **URL** : /account/emailAuth
- **METHOD** : /POST
- **REQUEST BODY** :

```
{
    "email":"duliesoures@gmail.com"
}
```

- **RETURN** :

성공

```
{
    "status": "SUCCESS",
    "message": "이메일을 보내기에 성공하였습니다.",
    "code": "9573"
}
```

### 2. 메인

#### 2-1. 민들레 생성

- **URL** : /dandelion/create
- **METHOD** : /POST
- **REQUEST BODY** :

```
{
    "name" : "노천 극장 뒷편",
    "location":{
        "longitude":127.04546648336702,
        "latitude":37.28187449622762
    },
    "description":"여기가 구경 핫스팟인데"
}
```

- **RETURN** :

성공

```
{
    "status": "SUCCESS",
    "message": "민들레 생성에 성공했습니다.",
    "data": {
        "createdAt": "2021-09-19T13:11:52.490Z",
        "level": 1,
        "_id": "614737180c51e4822031ded5",
        "name": "노천 극장 뒷편",
        "_creator": "6136538af29fa1655c012668",
        "location": {
            "type": "Point",
            "coordinates": [
                127.04546648336702,
                37.28187449622762
            ]
        },
        "description": "여기가 구경 핫스팟인데",
        "__v": 0
    }
}
```

#### 2-2. 민들레 가져오기

- **URL** : /dandelion/get
- **METHOD** : /POST
- **REQUEST BODY** :

```
{
    "centerPosition":{
        "latitude" : 37.28326843430806,
        "longitude":127.04454697578383
    },
    "maxDistance":100 //maxDistance는 최대 몇 m까지 불러올 것인가
}
```

- **RETURN** :

성공

```
{
    "status": "SUCCESS",
    "message": "민들레 불러오기에 성공했습니다.",
    "data": [
        {
            "name": "컵밥 먹는 곳",
            "level": 1,
            "_id": "6145e8d535a2ca50cc2054f6",
            "location": {
                "longitude": 127.04386746757788,
                "latitude": 37.2832631338081
            },
            "ovelap": false
        },
        {
            "name": "성호관 앞",
            "level": 1,
            "_id": "6145e95235a2ca50cc2054f8",
            "location": {
                "longitude": 127.04510657077695,
                "latitude": 37.28268537707143
            },
            "ovelap": false
        },
        {
            "name": "동방들",
            "level": 1,
            "_id": "6145e98935a2ca50cc2054fa",
            "location": {
                "longitude": 127.04547963410569,
                "latitude": 37.28350695642108
            },
            "ovelap": false
        }
    ]
}
```

---

### TroubleShooting

-
