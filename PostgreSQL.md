- サーバーを起動
```
docker-compose up
```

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
DROP SCHEMA public CASCADE;
```

- DBのスキーマを作成<br>
```
CREATE SCHEMA public;
```
