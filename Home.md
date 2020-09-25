**API inserção dos produtos** <br>
GET id Mercado e TOKEN e recebe por POST as demais colunas do produto <br>
http://www.ibout.com.br/api/produtos/conversorpythonprogram/{idMercado}/{token} <br>
Mercado id 32 <br>
codigo token o1gywg6zaoan31ntdwjnss <br>

[
{
      "codigo":"7986037351519",
      "descricao":"Alface Americana Bja                              ",
      "marca":"Ceasa                    ",
      "complemento":"",
      "grupo":"Verdura                                           ",
      "preco":"4.49",
      "preco_oferta":"0.00",
      "preco_clube":"0.00",
      "oferta":0,
      "estoque":"1",
      "codigo_interno":"070",
      "vasilha":"  ",
      "id_estabelecimento":35,
      "foto":"img\/7986037351519.png",
      "unidade":"UN",
      "visivel":1
   },
   {
      "codigo":"9996047314181",
      "descricao":"Cambuci Bdj                                       ",
      "marca":"Ceasa                    ",
      "complemento":"",
      "grupo":"Frutas                                            ",
      "preco":"3.95",
      "preco_oferta":"0.00",
      "preco_clube":"0.00",
      "oferta":0,
      "estoque":"8",
      "codigo_interno":"070",
      "vasilha":"  ",
      "id_estabelecimento":35,
      "foto":"img\/9996047314181.png",
      "unidade":"UN",
      "visivel":1
   },
   {
      "codigo":"9997574108156",
      "descricao":"Endro M\u00e7                                          ",
      "marca":"Ceasa                    ",
      "complemento":"",
      "grupo":"Frutas                                            ",
      "preco":"3.48",
      "preco_oferta":"0.00",
      "preco_clube":"0.00",
      "oferta":0,
      "estoque":"0",
      "codigo_interno":"070",
      "vasilha":"  ",
      "id_estabelecimento":35,
      "foto":"img\/9997574108156.png",
      "unidade":"UN",
      "visivel":1
   }
]


**Banco de dados MySQL** <br>
* url = jdbc:mysql://ibout.com.br:3306/iboutcom_conversor
* user = iboutcom_conversor
* pass = FZPkejhKZVRy
* driverClassName = com.mysql.cj.jdbc.Driver
* dialect = org.hibernate.dialect.MySQL5Dialect


