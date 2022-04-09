## docker on postgresで`select * from user;`のsqlで（1 row）としか表示されない。

postgresにはschemaというdbを区分けするための概念が存在する。
そのため通常は`select * from schema_name.table_name;`としなければならない。
以下のコマンドでschemaを設定することで毎回schemaを指定しなくても良くなる。

```sql
set search_path = schema_name;
```
