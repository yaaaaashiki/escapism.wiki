メール関係の機能を使用したい人は、.envというファイルを心優しい誰かからもらうか、自分のメールアカウントで以下を記述し、Escapismのルートに作成してください。
メール関係の機能を使わなければ、不要です。
If you want to use function of mail, you ask administrator for this app to give him .env file or describe following scripts and then install this to root directory

```
ADRESS='smtp.example.com'
DOMAIN='smtp.example.com'
USER_NAME='username@example.com'
PASSWORD='mail password'
```

Example (in case of Gmail)
```
ADRESS='smtp.gmail.com'
DOMAIN='smtp.gmail.com'
USER_NAME='username@gmail.com'
PASSWORD='アプリパスワード'
```