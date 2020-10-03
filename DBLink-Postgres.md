CREATE EXTENSION dblink; <br>
select pg_reload_conf(); <br>
SELECT dblink_connect('dblink', 'dbname=WRPDV'); <br>
select dblink_connect( 'dblinkWRPDV', 'dbname=WRPDV user=ibout password=*#ibout2020'); <br><br><br>


SELECT remote.*
FROM produtos local
INNER JOIN dblink('dblinkwerp','SELECT id, nome FROM "teste"') AS remote(id int, nome char)
ON local.prod_codigo = remote.id;