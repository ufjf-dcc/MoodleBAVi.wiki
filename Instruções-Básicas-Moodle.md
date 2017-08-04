# Requisitos Básicos de Instalação Moodle

- Um servidor web funcionando (por exemplo, o Apache) 
- Várias extensões do PHP, como por exemplo:
  - Mysql
  - Intl
  - Gd
  - Xmlrpc
  - Curl
  - mcrypt

Vale lembrar que se você esquecer de instalar alguma extensão do PHP,  a instalação será interrompida até o mesmo ser instalado corretamente.
- Um banco de dados funcionando (por exemplo, o MySQL), com uma base criada e credenciais para acesso.
- Um diretório para armazenamento dos dados de usuários, backups, etc, conhecido como "moodledata"
Para o Moodle enviar emails é necessário um servidor SMTP (por exemplo, o Postfix)

## Problemas de instação moodle

Umas dos problemas mais comuns de instalação do moodle no linux é o de da permissão(leitura, gravação e escrita) ao seguintes diretórios: /var/html/www/, /var/html/www/moodle/mod ,  /var/html/www/moodle/blocks, /var/html/www/moodle, /var/www/moodledata.
 
Para maior entendimento de como funciona as permissões no linux: ![Tabela de Permissão Linux](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/Representacao_permissao.png)

 
- Uns dos problemas da instalação do Moodle é quando os requisitos mínimos não são atendidos de acordo com cada versão. Abaixo uns exemplos: ![Erro de PHP](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/erro_php.png)

![Falta de extensão php](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/bdservidor.png)

Por falta de permissão de escrita e gravação pode gerar os erros:
![arquivo que falta no moodle](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/config.png)

![arquivo que falta no moodle](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/restauracao1.png
)


## O que cron.php? Para que serve?
É o script primário do Moodle.O cron auxilia alguns módulos do Moodle a executar tarefas de forma agendada. Por exemplo, o processo cron pode dizer ao Moodle para verificar todos os fóruns de discussão para que ele possa enviar cópias por email dos novos posts para os assinantes daquele fórum.
## A onde fica o cron.php? Como se executa?
 Está localizado no diretório admin.
 Ele não pode se auto-executar. E preciso ativar para executa-lo tanto no navegador quanto no terminal. Para saber como executar tanto no linux, windows e mac acesse : [Cron moodle](https://docs.moodle.org/all/pt_br/Cron)

## Módulo X Bloco
Todo módulo ou bloco é um plugin. O Moodle é composto por uma grande variedades de plugin das mais diversas funcionalidades.
 Definição de Plugin = qualquer tipo de código que pode ser 'plugged-in' para estender o Moodle.
Módulo de atividade = um tipo específico de plugin para adicionar uma nova atividade a um curso (por exemplo, fórum, teste, atribuição), em vez de, por exemplo, adicionar um novo tipo de inscrição (inscrição) ou tipo de pergunta do questionário (qtype) ou bloquear para Na borda da página (bloco).
Abaixo mais detalhes da variedade de Plugins existentes disponível no Moodle : 
![Plugin 1](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/plugin1%20.png)
Fonte :[Plugin Types moodle](https://docs.moodle.org/dev/Plugin_types)
![Plugin 2](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/plugin2.png)
Fonte :[Plugin Types moodle](https://docs.moodle.org/dev/Plugin_types)
![Plugin 3](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/plugin3.png)
Fonte :[Plugin Types moodle](https://docs.moodle.org/dev/Plugin_types)
![Plugin 4](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/plugin4.png)
Fonte :[Plugin Types moodle](https://docs.moodle.org/dev/Plugin_types)
![Plugin 5](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/plugin5.png)
Fonte :[Plugin Types moodle](https://docs.moodle.org/dev/Plugin_types)

## Estrutura do Módulo 

![Estrutura Módulo](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/estrutura_modulo.jpg)

maiores informações, Fonte :[Activity Module Moodle](https://docs.moodle.org/dev/Activity_modules)

 - Diretório backup
   * No diretório de backup ficam os arquivos responsáveis por salvar os dados do seu módulo durante o backup e restaurá-los durante a restauração. O Moodle oferece uma API de Backup e uma API de Restore.

 - db/access.php
   * Este arquivo define as capabilities criadas pelo módulo. Pelo menos uma capability é necessária: "addinstance".

 - db/install.xml
   * Este arquivo é utilizado na instalação de seu módulo. Nele estão definidas as tabelas (e campos) que serão criadas pelo módulo. 
   * Para criar este arquivo, veja a documentação sobre o XMLDB Editor.
   * É recomendável que o módulo tenha pelo menos uma tabela com o mesmo nome, com os campos "id", "name" e "course".

- db/upgrade.php
  * Este arquivo trata da atualização do módulo.

  Para atualizar seu módulo é necessário:
  * Alterar o "db/install.xml" para que novas instalações tenham a nova estrutura
  * Adicionar as instruções de atualização no arquivo "db/upgrade.php"
  * Atualizar o número da versão do módulo no arquivo "version.php"

 - Diretório "lang"
   * Assim como no bloco, este diretório guarda os pacotes de idioma de seu módulo.Cada idioma é um subdiretório ("en", "pt_br", "de", etc.) e dentro de cada diretório deve existir um arquivo com o mesmo nome do módulo (ex. lang/pt_br/certificate.php).

   * Existem 3 strings que devem ser declaradas: "pluginname", "modulename" e "modulenameplural".

 - Diretório pix

   * Este diretório guarda o ícone que você quer que o Moodle mostre ao lado do nome do seu módulo. O nome do arquivo deve ser "icon.gif" e é mostrado com uma resolução de 16x16. 

 - lib.php

   * Este arquivo é destinado às principais funções do módulo para funcionar integrado com o Moodle. Pelo menos três funções devem ser implementadas pelo módulo.

 - mod_form.php

   * Este arquivo é utilizado para criar e editar as instâncias do seu módulo. Ele contém os elementos presentes no formulário que são necessários para criar/editar uma instância do seu módulo.

 - View.php

   * Quando o Moodle renderiza o curso e gera os links para as atividades, ele faz isto referenciando o arquivo view.php dos módulos e passando como "id" o "course module id".


## Arquivos importantes 

Existem cinco arquivos que não estão presentes no pacote newmodule que 90% das vezes você irá adicionar ao seu novo modelo.
   * Locallib.php->O primeiro é locallib.php já descrito anteriormente.
   * Access.php->O segundo é access.php que deve ser salvo dentro de newmodule / db / folder.
Neste arquivo, você adicionará toda a capacidade usada por seu novo modelo e será carregada no horário de instalação ou no tempo de atualização. Para aprender a sintaxe da capacidade, consulte o mesmo arquivo em outros módulos em  : [NEW MODULE]( https://docs.moodle.org/en/Development:NEWMODULE_Adding_capabilities)

 - Settings.php
O terceiro arquivo faltando deve ser adicionado a newmodule / folder. É settings.php e descreve o formulário. Este formulário armazena configurações gerais para o seu novo modelo no objeto $ CFG do site. Por isso, é altamente recomendável dar às configurações gerais do seu novo modelo com nomes que começam com "newmodule_". Este arquivo é útil quando existe uma configuração que não depende da instância. Ou seja, se o seu novo modelo simula um telefone, você provavelmente salvará seu número de telefone neste formato de local de configuração de novo modelo ao invés de digitá-lo sempre que adicionar uma nova instância do seu novo modelo a um curso.



 - version.php

![variáveis de  version.php](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/version1.png)

![Variáveis de version Contunuação](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/version2.png)

 - Estrutura Bloco
   * block_simplehtml.php
   * db / access.php
   * Lang / en / block_simplehtml.php
   * version.php









 - Estrutura Banco de Dados
![Estrutura Banco Moodle](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/moodle_32_erd.png)
[Estrutura Banco de Dados](http://www.examulator.com/er/components/index.html)

![Estrutura do curso Moodle](https://github.com/ufjf-dcc/MoodleBAVi/blob/master/imageWiki/Course_modules_database.png)


## Debugging
   * Por padrão, o Moodle não mostra nenhuma mensagem de erro.
   * As mensagens de depuração destinam-se a ajudar a diagnosticar problemas e / ou ajudar os desenvolvedores do Moodle.
   * Existe uma opção para escolher se deseja exibir mensagens de erro ou simplesmente gravá-las nos logs do servidor.

## Como integrar Repositório no moodle?

maiores informações... 

Dropbox:
[DROPBOX](https://www.moodlelivre.com.br/tutoriais-e-dicas/646-como-habilitar-repositorio-dropbox-no-moodle-2-x)

google Drive :

[GOOGLE DRIVE](https://docs.moodle.org/33/en/Google_Apps_Integration)

[GOOGLE DRIVE](https://apps.carleton.edu/moodledocs/docs/gdrive/)

[GOOGLE DRIVE](http://www.iperiusbackup.net/pt-br/como-habilitar-a-api-do-google-drive-e-obter-credenciais-de-cliente/)


## Fonte de Pesquisa 

 - [Moodle para desenvolvedores](http://danielneis.github.io/moodleparadesenvolvedores/)
 - https://moodle.org/?lang=pt_br



























 


 



