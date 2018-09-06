家計簿app 用のメモです。

- adminユーザー初期設定
```
$ heroku pg:reset DATABASE
$ heroku run rails db:migrate
$ heroku run rails console
> User.create!(name: 'admin', email: '(admin用メールアドレス)', password: '***', password_confirmation: '***', admin: true) 
```
