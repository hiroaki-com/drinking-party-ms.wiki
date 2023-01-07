- dockerのDBコンテナへ入る<br>
```
docker-compose exec db bash
```

- PostgreSQL へ接続<br>
```
psql -U postgres
```

- DBをDrop<br>
```
psql -U postgres
```

- DBのスキーマを作成<br>
```
CREATE SCHEMA public;
```
