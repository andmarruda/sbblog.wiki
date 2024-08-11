Após clonar o repositório do SBBlog para a pasta no seu servidor deve configurar o arquivo .env com as configurações idéias do seu servidor e rodar os seguintes comandos no terminal.

Clone esse projeto para a pasta do seu serivor que irá executar o SBBlog.

> git clone https://github.com/andmarruda/sbblog.git

Instalando as dependências do arquivo composer.json

> composer install

> php artisan vendor:publish --provider="Lunaweb\RecaptchaV3\Providers\RecaptchaV3ServiceProvider"

Caso não tenha o composer instalado siga os passos do site oficial do composer.

<a href="https://getcomposer.org/download/" target="_blank">Composer WebSite</a>

Lembre-se de alterar o arquivo .env adicionando o banco de dados pgsql, mysql, etc...
o DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME e DB_PASSWORD.

Para maiores informações sobre o arquivo .env recomendo ler a documentação oficial pelo seguinte link.
[https://laravel.com/docs/11.x/configuration#accessing-configuration-values](https://laravel.com/docs/11.x/configuration#accessing-configuration-values)
Mas o SBBlog até o presente momento utiliza somente a parte de banco de dados e de APP do laravel, configurações de email, aws, etc... ainda não estão implementadas.

Alterar as configurações de TIMEZONE no arquivo config/app.php
	'timezone' => 'UTC'
Adicionar a sua timezone correspondente no meu caso 'America/Sao_Paulo'.
Feito isso utilize os comandos para configurar os requisitos do sistema.

> sudo php artisan storage:link

Para tornar acessível os arquivos enviados através do upload.

> sudo php artisan migrate

Para criar a estrutura de banco de dados

> sudo php artisan db:seed

Para permitir o funcionamento da API e do VueJS é necessário habilitar a API no Laravel 11.

> php artisan install:api

O Sbblog 2.0 conta com o poder do VueJS para instalar o painel administrativo é necessário instalar as dependências do npm.

> npm install

Para poder utilizar o VueJS também contamos com JWT assim tornando o sistema mais seguro e confiável.
Precisa gerar o segredo do JWT.

> php artisan jwt:secret

Para gerar o primeiro usuário do sistema, ao logar no admin será obrigado a criar um novo usuário e o primeiro do sistema é sempre desabilitado.

Username: admin@admin.com

Password: firstUser123

Em breve estarei postando vídeos de como configurar e cadastrar artigos utilizando o SBBlog.