CREATE EXTENSION dblink; <br>
select pg_reload_conf(); <br>
SELECT dblink_connect('dblink', 'dbname=WRPDV'); <br>
select dblink_connect( 'dblinkWRPDV', 'dbname=WRPDV user=ibout password=*#ibout2020'); <br>