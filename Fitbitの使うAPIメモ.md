# 体重登録
https://dev.fitbit.com/build/reference/web-api/body/#log-weight

```
curl --location --request POST 'https://api.fitbit.com/1/user/-/body/log/weight.json?weight=75.6&date=2021-07-12&time=08:13:55' \
--header 'Authorization: Bearer　{{token}}'
```

# 体脂肪率登録

https://dev.fitbit.com/build/reference/web-api/body/#log-body-fat

```
curl --location --request POST 'https://api.fitbit.com/1/user/7NV88N/body/log/fat.json?fat=22.4&date=2021-07-11&time=08:11:55' \
--header 'Authorization: Bearer {{token}}'
```

# Open API Spec
https://dev.fitbit.com/build/reference/web-api/explore/
