# BAVi PHP API
 __Versão Atual__: php_0.1
## Instalação
 A API faz da biblioteca [cURL](https://curl.haxx.se/), que é Utilizada para o processo de envio de mensagens _POST_ ao servidor com os vídeos. É necessário que a mesma esteja corretamente configurada no servidor que for fazer uso da API.

 Detalhes de como configurar a biblioteca cURL para PHP podem ser encontrados [aqui](http://php.net/manual/en/book.curl.php).

 Apenas esta biblioteca externa é utilizada, e contanto que a mesma esteja configurada, a API pode ser utilizada sem problemas.
## Estruturação
 Todo o código da API esta contido em apenas 1 [arquivo](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/BAVi_API_v%20php_0_1.php).

 Temos 2 classes:
 - BAViRequest
    - Utilizada para representar requerimentos feitos ao servidor, esta classe armazena todos os dados do _JSON_ utilizado nos processos de _POST_, além de também armazenar o _ID_ do processo requerido ao servidor após uma ação de requerimento bem sucedida.
 - BAViClient
    - Utilizada pra representar os serviços prestados pelo servidor, esta classe utiliza objetos do tipo _BAViRequest_ para gerar o conteúdo e enviar todas as mensagens _POST_ geradas pelo usuário ao servidor.
## Utilizando
 A utilização da API é simples (idêntica a utilização da versão da API em _Java_). O usuário deve criar um objeto do tipo _BAViRequest_, preenchê-lo com os dados necessários para o requerimento que ele for enviar ao servidor e utilizar um objeto do tipo _BAViClient_ para gerar a mensagem e enviá-la via _POST_ para o servidor.

__EX__ 
```php
$request= new BAViRequest;
$request->put("content", "http://va05-cps.rnp.br/riotransfer/rnp/treinamentos/videoaulas/modulo_3/modulo_3.mp4");
$request->put("idservice", "VideoTeste");
$request->put("idmedia", "videoaula@RNP");
$request->put("version", "php_0.1");
$request->addMetadata("keyword", "noticia");
$apiTest = new BAViClient("http://127.0.0.1:8080/");
$resultJSON = $apiTest->send($test,TRANSCRIPTION_ANNOTATION_AND_RECOMMENDATION, false);

$apiTest->request($test);

```
