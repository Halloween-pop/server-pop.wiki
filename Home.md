# Base URI: http://3.215.131.244:3000
\
\
[]()
# 회원 관리
## 가입
```http
POST /api/auth/signup
```
> Context-type : application/json


\
[]()
**Request**
```json
{
    "success": true,
    "message": "회원가입 성공",
    "data": 24
}			
```
\
[]()
**Response**
> 필요한 파라미터를 전달하지 않은경우
```json
{
    "success": false,
    "message": "필요한 값이 없습니다. 없는 값은 nickname 입니다"
}
```

> 이미 존재하는 아이디거나 닉네임인 경우
```json
{
    "success": false,
    "message": "존재하는 아이디 및 닉네임 입니다."
}			
```
\
\
[]()
| Key | Value | Type |
|:---:|:---:|:---:|
| id | 아이디 | CHAR(45)|


| AnalysisActivity | CategoryFragment | DetailedActivity | CategoryContentFragment |
|:---:|:---:|:---:|:---:|
|![image](./readmeImg/capture/AnalysisActivity.png)|![image](./readmeImg/capture/CategoryFragment.png)|![image](./readmeImg/capture/DetailedActivity.png) |![image](./readmeImg/capture/CategoryContentFragment.png)