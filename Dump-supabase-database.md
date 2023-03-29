In order to avoid typing password every time, we can export PGPASSWORD variable
```shell
export PGPASSWORD=password
```

If password contains "!", password string can be wrapped with single quotes (`'`) and that should escape existing special characters
```shell
export PGPASSWORD='password!'
```


Dump database with all schemas

```shell
pg_dump --username postgres --host db.lcfztnwcvbwktlagmxdm.supabase.co --file 2023-03-29-init.sql --schema-only
```


Dump only `public` schema
```shell
pg_dump --username postgres --host db.lcfztnwcvbwktlagmxdm.supabase.co --schema public --file 2023-03-29-init.sql --schema-only 
```