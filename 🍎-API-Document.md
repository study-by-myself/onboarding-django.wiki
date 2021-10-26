## Board CRUD `/post`

### Create `POST` `/`

게시글을 생성합니다.

```python
# request

{
	"title": STRING,
	"content": STRING
}
```

### Read `GET` `/`

게시글 리스트를 불러옵니다.

```python
# request

{}
```

### Read Detail `GET` `/<id:int>`

게시글 상세 페이지를 조회합니다.

```python
# request

{}
```

### Update `PUT` `/<id:int>`

게시글을 업데이트합니다.

```python
# request

{
	"title": STRING,
	"content": STRING
}
```

### DELETE `DELETE` `/<id:int>`

게시글을 삭제합니다.

```python
# request

{}
```

### Pagination `GET` `/?limit=5&offset=0`

기본적으로 5개로 설정되어 있습니다. limit과 offset을 자유롭게 바꿀 수 있습니다.

```python
# request

{}
```

## 회원 `/user`

### 회원가입 `POST` `/signup`

```python
# request

{
	"nickname": STRING,
	"username": STRING,
	"email": STRING,
	"password": STRING,
}
```

### 로그인 `POST` `/api-auth/login`

```python
# request

{
	"nickname": STRING,
	"password": STRING,
}
```

### 로그아웃 `DELETE` `/api-auth/logout`

```python
# request

{}
```