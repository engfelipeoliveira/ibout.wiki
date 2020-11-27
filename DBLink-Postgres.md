ertensao contrib deve estar instalada no servidor do banco de dados Postgres<br>
CREATE EXTENSION dblink; <br>
select pg_reload_conf(); <br><br> 
select dblink_connect( 'dbwrpdv', 'dbname=wrpdv user=ibout password=*#ibout2020'); 
<br>OU<br> 
select dblink_connect( 'dbwrpdv', 'dbname=wrpdv');<br><br><br>
Para testar se o dblink funcionou:<br> 
SELECT remote.* FROM dblink('dbwrpdv','SELECT tpc_cod_interno FROM "tabprecos2"') AS remote(tpc_cod_interno varchar(1000));