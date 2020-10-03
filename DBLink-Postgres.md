CREATE EXTENSION dblink; <br>
select pg_reload_conf(); <br>
select dblink_connect( 'dblinkWRPDV', 'dbname=WRPDV user=ibout password=*#ibout2020'); OU select dblink_connect( 'dblinkWRPDV', 'dbname=wrpdv');<br><br><br>

SELECT remote.* FROM dblink('dblinkWRPDV','SELECT tpc_cod_interno FROM "tabprecos2"') AS remote(tpc_cod_interno varchar(1000));