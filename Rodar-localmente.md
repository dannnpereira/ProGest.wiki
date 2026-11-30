# Rodar localmente

Pré-requisitos: **Java 21** e **Node.js 20+**.

## 1. API (porta 8081, H2 em arquivo)

```bash
cd backend/Backend_api
./mvnw spring-boot:run
```

Para entrar no ERP, crie `backend/Backend_api/src/main/resources/local.properties` (não vai para o git):

```properties
progest.admin.senha=uma-senha-com-8-ou-mais
# opcional: dados de exemplo para a apresentação
progest.demo.ativo=true
# opcional: sem SMTP, escreve no console o link do "Esqueceu a senha?"
progest.senha.logar-link=true
```

O administrador padrão é `amaralalambrados109@gmail.com` (troque com `progest.admin.email`).

## 2. Site (http://localhost:4200)

```bash
cd progest && npm install && npm start
```

## 3. ERP (http://localhost:4201)

```bash
cd erp && npm install && npx ng serve --port 4201
```

Os dois encaminham `/api` para `http://localhost:8081` (`proxy.conf.json`).

## Com Docker

```bash
cp .env.example .env   # ajuste ADMIN_SENHA e, se quiser, DOCKERHUB_USUARIO=local
docker compose up -d --build
```

Abre o site em http://localhost/ e o ERP em http://localhost/erp/.

## Testes

```bash
cd backend/Backend_api && ./mvnw test   # API
cd progest && npm test                  # site
cd erp && npm test                      # ERP
```

As mesmas suítes rodam no GitHub Actions (ver [[CI CD]]).

## Problemas comuns

| Sintoma | Causa provável |
|---|---|
| ERP diz que o login é inválido | `local.properties` sem `progest.admin.senha` (ou senha com menos de 8 caracteres) |
| Site carrega, mas o configurador fica vazio | API não está rodando na 8081 |
| Link de nova senha não chega | Sem SMTP configurado: use `progest.senha.logar-link=true` e pegue o link no console |
