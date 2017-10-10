# BAVi PHP API
__Versão Atual:__ php_0.2

Exemplo de como utilizar a API, assim como preparar o servidor para rodá-la podem ser encontrados [aqui](https://github.com/ufjf-dcc/MoodleBAVi/wiki/Utiliza%C3%A7%C3%A3o-PHP-API).
## Classe _BAViRequest_
Representação de um requerimento ao servidor.

__Campos Privados__
 - $JSON
   - Array com os campos necessários para a criação do objeto JSON enviado ao servidor BAVi.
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
## Classe _BAViClient_
Representação de um client do serviço BAVi.

__Campos Privados__
 - $restUrl
   -Campo que armazena o resto da URL para acessar o serviços do servidor.

__Funções Publicas__
 - __construct($url,$restServerName)
   - Função construtora
      - $url = url para o servidor
      - $restServerName = nome do servidor rest (presente nas versões >=__php_v0.2__)
 - request($req)
   - Retorna o status do requerimento enviado ao servidor em forma de um JSON (se o mesmo esta pronto, ainda em execução ou se o requerimento não existe no servidor). É necessário que o requerimento passado tenha sido usado em uma função `send` bem sucedida.
      - $req = objeto do tipo _BAViRequest_
 - send(&$req, $actions, $response)
   - Envia um requerimento junto da ação que o servidor deve fazer sobre ele.
      - &$req = objeto do tipo _BAViRequest_, passado por referencia
      - $actions = uma das constantes utilizadas na API
      - $response = valor boolean, representando se o servidor deve retornar a mensagem
 - sendCallback(&$req, $actions, $destiny)
   - Idem a send, porém o retorno é enviado ao servidor destino indicado.
      - &$req = objeto do tipo _BAViRequest_, passado por referencia
      - $actions = uma das constantes utilizadas na API
      - $destiny = url do servidor de destino.
## Classe _BAViQuery_
Representação de uma Busca a ser executada pelo servidor.

__Campos Privados__
 - $Params
   -Campo que armazena os parâmetros da busca.
 - $ReturnSize
   -Campo que armazena a quantidade máxima de elementos que a busca deve retornar(Não utilizado na versão __php_0.2__)

__Funções Publicas__
 - put($key,$val)
   - Adiciona um campo ao array de parâmetos Prams.
      - $key = chave do campo
      - $val = valor do campo
 - generateMessage()
   - Retorna um JSON formado pelos campos do array Param.
## Constantes definidas pela API
### Utilizadas em funções publicas
- TRANSCRIPTION
  - Usada nas funções `send` e `sendCallback` para dizer ao servidor para apenas transcrever o áudio.
- ANNOTATION
  - Usada nas funções `send` e `sendCallback` para dizer ao servidor para apenas fazer notações semânticas.
- TRANSCRIPTION_AND_ANNOTATION
  - Usada nas funções `send` e `sendCallback` para dizer ao servidor para transcrever o áudio e fazer notações semânticas.
- ANNOTATION_AND_RECOMMENDATION
  - Usada nas funções `send` e `sendCallback` para dizer ao servidor para apenas fazer notações semânticas e recomendações.
- TRANSCRIPTION_ANNOTATION_AND_RECOMMENDATION
  - Usada nas funções `send` e `sendCallback` para dizer ao servidor para fazer todas as ações descritas acima
- QUERY_VIDEO_ONLY
  - Usadas na função `query` para especificar o tipo de mídia ser retornada (Não implementado)
- QUERY_TEXT_ONLY
  - Usadas na função `query` para especificar o tipo de mídia ser retornada (Não implementado)
- QUERY_TEXT_AND_VIDEO
  - Usadas na função `query` para especificar o tipo de mídia ser retornada (Não implementado)
### Utilizadas em funções privadas
- SERVER_TRANSCRIPTION
- SERVER_ANNOTATION
- SERVER_RECOMMENDATION
- SERVER_CHECKFINISH
- SERVER_QUERY