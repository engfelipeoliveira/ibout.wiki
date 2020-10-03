CREATE EXTENSION dblink; <br>
select pg_reload_conf(); <br>
select dblink_connect( 'dblinkWRPDV', 'dbname=WRPDV user=ibout password=*#ibout2020'); <br><br><br>


SELECT remote.* FROM dblink('dblinkwerp','SELECT prun_prvenda FROM "produn"') AS remote(prun_prvenda varchar(1000));