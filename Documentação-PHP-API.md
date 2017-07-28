# Documentação PHP API
__Versão:__ php_0.1

Exemplo de como utilizar a API, assim como preparar o servidor para rodá-la podem ser encontrados [aqui](../Utilização-PHP-API).
## Classe _BAViRequest_
Representação de um requerimento ao servidor.

__Campos__
 - $JSON
   - Array com os campos necessários para a criaação do objeto JSON enviado ao servidor BAVi.
 - $MetaData
   - Array com campos extras para a criação do objeto JSON enviado ao servidor BAVi.

__Funções Publicas__
 - put($key,$val)
   - Adiciona um campo ao array JSON.
      - $key = chave do campo
      - $val = valor do campo
 - addMetadata($key,$val)
   - Adiciona um campo ao array MetaData.
      - $key = chave do campo
      - $val = valor do campo
 - getMetadata($key)
   - Retorna o valor do campo $key da MetaData
      - $key = chave do campo
 - printdMetadata()
   - Realiza um _"echo"_ com todos os campos do array MetaData, acompanhados de suas chaves
 - generateJason()
   - Retorna um JSON formado pelos campos dos arrays MetaData e JSON