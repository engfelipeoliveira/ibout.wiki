* Download e extrair NSSM (https://nssm.cc/release/nssm-2.24.zip)
* Abrir o prompt DOS e executar `nssm.exe install`

* Diretorio do java: C:\tools\Java\jdk-11.0.8\bin\java.exe
* Diretorio de start: C:\DEV\prj\ibout\ibout
* Parametros: ibout.jar o1gywg6zaoan31ntdwjnss 32
* Nome do servico: IboutConversor

<br><br><br><br>

nssm.exe install IboutConversor %cd%/java/bin/java.exe -jar %cd%/ibout.jar o1gywg6zaoan31ntdwjnss 32
<br>
nssm.exe set IboutConversor AppDirectory %cd%