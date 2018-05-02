# 実行するコマンド
# Executation command
## Database creation for test environment
```
rails db:migrate:reset RAILS_ENV=test
```

## Test executation
```bash
bundle exec rails spec 
```