* codigo: mapeamento
* descricao: mapeamento
* marca: mapeamento
* complemento: mapeamento
* grupo: mapeamento
* preco: mapeamento (substitui , por .)
* preco_oferta: mapeamento (substitui , por .)
* preco_clube: mapeamento (substitui , por .)
* oferta: Se oferta igual a "S" entao 1 senao 0
* estoque: Se estoque e not null e diferente de 0 entao estoque senao parametro minimo de estoque
* codigo_interno: mapeamento
* vasilha: Se vasilha not null entao "S" senao "N"
* id_estabelecimento: id do cliente informado no programa local
* foto Se foto e null entao "img/" +  codigo + ".png" senao foto
* unidade: Se contem parametro termo peso entao retorna "KG" senao "UN"
* visivel: Sempre 1