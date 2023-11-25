Português - pt-BR

Estamos em fase de desenvolvimento.

Para adicionar o recaptcha no sistema é necessário adicionar 2 chaves no seu .env.

RECAPTCHAV3_SITEKEY=chave

RECAPTCHAV3_SECRET=chave

Essas chaves são utilizadas no formulário de comentário e na página de autenticação.

Após isso rode o comando para habilitar o provider.

php artisan vendor:publish --provider="Lunaweb\RecaptchaV3\Providers\RecaptchaV3ServiceProvider"

Isso trás mais segurança ao Blog e evita tentativas maliciosas.

--------------------------------------------------------------------------------------------------------------

English

We're in developing phase.

To add recaptcha on the system is necessary add 2 key into your .env.

RECAPTCHAV3_SITEKEY=key

RECAPTCHAV3_SECRET=key

These keys are utilized in the comment form and authentication page.

Runs the command to enable provider.

php artisan vendor:publish --provider="Lunaweb\RecaptchaV3\Providers\RecaptchaV3ServiceProvider"

This brings more security to the Blog avoiding malicious tries.