# Formulário de Contato - Node.js

Atividade da Aula 05. Formulário de contato que roda no navegador e manda os dados pra um servidor em Node.js (Express). O servidor valida os dados, confere o reCAPTCHA e envia o email usando o Nodemailer (SMTP) ou a API do Mailtrap.

## Tecnologias

- Node.js
- Express
- Nodemailer
- deep-email-validator
- Google reCAPTCHA v2
- Mailtrap (SMTP e API)
- dotenv
- nodemon

## Estrutura

```
contact-form-test/
├── public/
│   ├── contactform.html
│   ├── style.css
│   └── app.js
├── server.js         -> envio por SMTP (Nodemailer)
├── server-api.js     -> envio pela API do Mailtrap
├── email-test.js     -> teste de email no sandbox do Mailtrap
├── .env.example
└── package.json
```

## Como rodar

Precisa ter o Node.js instalado (de preferência a versão 18 ou mais nova, por causa do `fetch`).

1. Clonar o repositório e entrar na pasta:

```
git clone <link-do-repositorio>
cd contact-form-test
```

2. Instalar as dependências:

```
npm install
```

3. Copiar o arquivo `.env.example` e renomear a cópia para `.env`. Depois preencher com as suas credenciais do Mailtrap e a SECRET KEY do reCAPTCHA.

4. Rodar o servidor:

```
npm run dev
```

ou, sem o nodemon:

```
npm start
```

5. Abrir no navegador: http://localhost:3000/

Se quiser usar o envio pela API do Mailtrap em vez do SMTP:

```
npm run start:api
```

E pra rodar o teste de email no sandbox (precisa do `SMTP_HOST='sandbox.smtp.mailtrap.io'`, `SMTP_PORT=2525`, `TEST_INBOX_ID` e `ACCOUNT_ID` no `.env`):

```
npm run test:email
```

## Sobre o reCAPTCHA

No `contactform.html` está a site key de teste que o próprio Google disponibiliza (ela sempre aprova e funciona no localhost). Pra usar com ela, coloque no `.env` a secret key de teste correspondente:

```
RECAPTCHA_SECRET_KEY='6LeIxAcTAAAAAGG-vFI1TnRWxMZNFuojJ4WifJWe'
```

Pra usar de verdade é só criar as chaves no console do reCAPTCHA (v2, "I'm not a robot Checkbox"), trocar o `data-sitekey` no HTML e colocar a sua SECRET KEY no `.env`.

## Observações

- O `.env` não vai pro repositório (está no `.gitignore`), só o `.env.example` sem as senhas.
- A validação do email é feita com o `deep-email-validator`, que confere o formato, erros de digitação, emails descartáveis, DNS e SMTP.
- Se aparecer "Email não é válido" com `reason: smtp` mesmo com um email certo, é porque a internet bloqueia a porta 25 (acontece bastante em rede de casa/escola). Aí a checagem de SMTP do validador não consegue terminar.
