# 体重登録
https://dev.fitbit.com/build/reference/web-api/body/#log-weight

```
curl --location --request POST 'https://api.fitbit.com/1/user/-/body/log/weight.json?weight=75.6&date=2021-07-12&time=08:13:55' \
--header 'Authorization: Bearer　{{token}}'
```