前提：
API 有設權限，要 Token 驗證才能呼叫

本機端測試：
1. `docker-compose up` 會自動生成 superuser token，可在後台 Auth Token > Tokens 複製
2. 呼叫網址: http://localhost:8000/107/api/builder
3. 呼叫時把 Token 帶入 Request Header:
```
url = 'http://localhost:8000/107/api/builder'
headers = {
    'Authorization': 'Token 4edead7fcb83d92f63a6947d2dd49brr348e969c',  # 範例非正式 token
}
data = {
    'token': '9800500100020202+++F01肉豬#300009000000050000000G02白肉雞#400100000000097500013+016209331000000000000010+++++++',
}
requests.post(url=url, data=data, headers=headers)
```