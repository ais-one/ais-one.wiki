Welcome to the ais-one wiki!

- https://www.postgresql.org/docs/10/app-pgdump.html
- https://www.postgresql.org/docs/10/app-psql.html

```
pg_dump -d dbname -h host -p port -U username -W -a -t my_table my_db | psql target_db

-a = data only, no schema, for first time run, need to omit a
```
