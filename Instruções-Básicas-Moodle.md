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
