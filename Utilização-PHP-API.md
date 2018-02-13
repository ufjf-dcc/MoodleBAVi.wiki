# BAVi PHP API
 __Versão Atual__: php_0.2

## Instalação
 A API faz uso da biblioteca [cURL](https://curl.haxx.se/), que é Utilizada para o processo de envio de mensagens _POST_ ao servidor com os vídeos. É necessário que a mesma esteja corretamente configurada no servidor que for fazer uso da API.

 Detalhes de como configurar a biblioteca cURL para PHP podem ser encontrados [aqui](http://php.net/manual/en/book.curl.php).

 Apenas esta biblioteca externa é utilizada, e contanto que a mesma esteja configurada, a API pode ser utilizada sem problemas.
## Estruturação
 Todo o código da API esta contido em apenas 1 [arquivo](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/BAVi_API_v%20php_0_1.php).

 Temos 3 classes:
 - BAViRequest
    - Utilizada para representar requerimentos de transcrição, anotação semântica e recomendação feitos ao servidor.Esta classe armazena todos os dados do _JSON_ utilizados nos processos de _POST_, além de também armazenar o _ID_ do processo requerido ao servidor após uma ação de requerimento bem sucedida.
 - BAViQuery
    - Utilizada para representar requerimentos de busca feitos ao servidor.Esta classe armazena todos os dados do _JSON_ utilizados nos processos de _POST_ enviados ao servidor.
 - BAViClient
    - Utilizada pra representar os serviços prestados pelo servidor, esta classe utiliza objetos do tipo _BAViRequest_ para gerar o conteúdo e enviar todas as mensagens _POST_ geradas pelo usuário ao servidor.

A documentação das funções publicas destas classes pode ser encontrada na seção [Documentação PHP API](https://github.com/ufjf-dcc/MoodleBAVi/wiki/Documenta%C3%A7%C3%A3o-PHP-API) da wiki.
## Utilizando
 A utilização da API é simples (idêntica a utilização da versão da API em _Java_). O usuário deve criar um objeto do tipo _BAViRequest_ ou _BAViQuery_, preenchê-lo com os dados necessários para o requerimento que ele for enviar ao servidor e utilizar um objeto do tipo _BAViClient_ para gerar a mensagem e enviá-la via _POST_ para o servidor.

__EX - Request__ 
```php
//Enviando um Request
$request= new BAViRequest;
$request->put("content", "http://va05-cps.rnp.br/riotransfer/rnp/treinamentos/videoaulas/modulo_3/modulo_3.mp4");
$request->put("idservice", "VideoTeste");
$request->put("idmedia", "videoaula@RNP");
$request->put("version", "php_0.1");
$request->addMetadata("keyword", "noticia");

$api= new BAViClient("http://127.0.0.1:8080/","ServidorRest");

$sendResult = $api->send($request,TRANSCRIPTION_ANNOTATION_AND_RECOMMENDATION, false);

$requestResult = $apiTest->request($test);
```
No exemplo, criamos um requerimento na variável `$request` e o preenchemos com os dados necessários para a criação do requerimento utilizando o a função `put`:
- content
   - URL para o vídeo
- idservice
   - ID para o serviço
- idmedia
   - ID da mídia 
- version
   - Versão da API (usado apenas para controle interno, mas necessário)

__IMPORTANTE__ na versão __php_0.1__ o construtor da classe _BAViClient_ não requer o nome do servidor _Rest_ e utiliza como padrão o nome "_RestServer"_.

Então colocamos qualquer _metadata_ extra que quisermos (no exemplo, colocamos uma 'keyword')

Uma vez que tenhamos configurado o requerimento, criamos o objeto `$api` e passamos como parâmetro para o seu construtor o endereço do servidor do serviço do BAVi.

Com o objeto `$api` nós podemos passar e receber mensagens do servidor.

No exemplo enviamos o requerimento de um serviço ao servidor utilizando a função `send` e verificamos se o serviço requerido já esta pronto com a função `request`

As variáveis `$sendResult ` e `$requestResult ` representam o retorno do servidor (um JSON, que pode ser transformado em um array utilizando `json_decode($sendResult ,true)` e `json_decode($requestResult ,true)`).

__EX - Query(Ver >= 0.2)__ 
```php
//Enviando uma Query
$query= new BAViQuery;
$query->put("content", "rede");
$query->put("idservice", "Teste");
$query->put("op", "mediaresource");

$api= new BAViClient("http://127.0.0.1:8080/","ServidorRest");

$queryResult = $api->query($query,1);
```
No exemplo, criamos uma busca na variável `$query` e o preenchemos com os dados necessários para a criação do requerimento utilizando o a função `put`:
- content
   - Palavra(s) chave
- idservice
   - ID para o serviço
- idmedia(Não utilizado no exemplo)
   - ID interno de alguma mídia já tratada pelo servidor.
- op
   - Tipo de operação de busca; Há diversos tipos diferentes de buscas. Abaixo estão as possíveis operações de busca realizáveis e os campos necessários para executá-las:
      - resource: idmedia
      - category: idmedia
      - transcription: idmedia
      - allservice: idservice
      - relateto: idmedia
      - mediaresource: idservice + content
      - mediacategory:  idservice +content 

Uma vez que tenhamos configurado o requerimento de busca, criamos o objeto `$api` e passamos como parâmetro para o seu construtor o endereço do servidor do serviço do BAVi.

Com o objeto `$api` nós podemos passar e receber mensagens do servidor.

No exemplo enviamos o requerimento do serviço de busca utilizando a função `query` e armazenamos o resultado na variável `$queryResult`. Note que o valor 1 passado a função não possui funcionalidade na versão atual, e será ignorado.

A variáveis `$queryResult ` representa o retorno do servidor (um JSON, que pode ser transformado em um array utilizando `json_decode($queryResult ,true)`.