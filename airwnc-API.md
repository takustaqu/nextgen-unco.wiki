## エンドポイント

http://api.airwn.co

- パラメーターの渡し方
    - ->まあPOSTでもGETでも。

## トイレの一覧を取得

    /api/get_toilets

[sample](http://api.airwn.co/api/get_toilets)

### 想定パラメーター

- lat
- lng
- ownerid(所有者IDのみが指定されている場合は、所有者のマッチするトイレ全てを列挙)
- alert(ここがtrueの場合、リストされたトイレに全てにレスキューメッセージがpushされる)

## トイレの詳細を取得

    /api/get_toilet_detail

[sample](http://api.airwn.co/api/get_toilet_detail?id=00000)

### 想定パラメーター

- id(トイレの一意なID)


## ユーザーの詳細を取得

    /api/get_user_detail

[sample](http://api.airwn.co/api/get_user_detail?id=22212)

### 想定パラメーター

- id(ユーザーの一意なID)
- username(出来ればユーザーネームでも引けるように)
- いずれのパラメーターも指定されていない場合、ログインしているカレントユーザーの情報を返す


## 特定のトイレに利用許可申請

    /api/request_toilet_use

- id(トイレの一意なID)


