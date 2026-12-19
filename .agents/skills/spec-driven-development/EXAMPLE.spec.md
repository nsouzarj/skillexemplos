# Spec: Cadastro de Usuário

**Status:** Approved
**Feature:** `cadastro-usuario`
**Arquivo:** `specs/cadastro-usuario.spec.md`
**Última atualização:** 2026-12-19

> Este arquivo é um exemplo de referência para a skill `spec-driven-development`.
> Copie a estrutura, troque o conteúdo e mantenha o mesmo nível de detalhe.

---

## 1. Objetivo e critérios de aceite

**Objetivo:** permitir que uma pessoa crie uma conta informando nome, e-mail e senha, e confirme o e-mail antes de poder fazer login.

**Casos de uso**
- UC-1: visitante se cadastra com dados válidos.
- UC-2: visitante tenta se cadastrar com e-mail já existente.
- UC-3: visitante confirma o e-mail pelo link recebido.

**Critérios de aceite**

| ID | Critério |
|----|----------|
| CA-1 | Dados válidos criam o usuário com status `PENDENTE` e retornam `201`. |
| CA-2 | E-mail já cadastrado retorna `409`, sem revelar dados da conta existente. |
| CA-3 | Nome vazio ou com mais de 100 caracteres retorna `422`. |
| CA-4 | E-mail em formato inválido retorna `422`. |
| CA-5 | Senha com menos de 10 caracteres retorna `422`. |
| CA-6 | A senha nunca é armazenada nem registrada em log em texto puro. |
| CA-7 | Após o cadastro, um e-mail de confirmação é enviado com token de uso único. |
| CA-8 | Token válido muda o status para `ATIVO` e retorna `200`. |
| CA-9 | Token expirado (mais de 24 h), já usado ou inexistente retorna `400`. |
| CA-10 | Usuário `PENDENTE` não consegue fazer login. |

---

## 2. Fora de escopo

- Login, logout e recuperação de senha (specs próprias).
- Cadastro via login social (Google, etc.).
- Autenticação em dois fatores.
- Tela de administração de usuários.
- Reenvio do e-mail de confirmação (fica para a versão 2).

---

## 3. Modelo de dados e premissas arquiteturais

**Premissas**
- API REST com JSON, organizada em camadas: controller, serviço e repositório.
- O envio de e-mail é feito por uma interface `EmailSender`, que pode ser trocada por um fake nos testes.
- E-mails são normalizados (minúsculas, sem espaços nas pontas) antes de qualquer comparação.

**Tabela `usuarios`**

| Coluna | Tipo | Regra |
|--------|------|-------|
| `id` | UUID | PK |
| `nome` | varchar(100) | obrigatório |
| `email` | varchar(254) | obrigatório, único (índice único) |
| `senha_hash` | varchar(255) | obrigatório |
| `status` | enum | `PENDENTE` \| `ATIVO` (padrão `PENDENTE`) |
| `criado_em` | timestamp UTC | obrigatório |

**Tabela `tokens_confirmacao`**

| Coluna | Tipo | Regra |
|--------|------|-------|
| `id` | UUID | PK |
| `usuario_id` | UUID | FK para `usuarios.id` |
| `token_hash` | varchar(64) | SHA-256 do token; o token em si nunca é salvo |
| `expira_em` | timestamp UTC | criado_em + 24 h |
| `usado_em` | timestamp UTC | nulo até o uso |

---

## 4. Contrato de API

### `POST /api/usuarios`

**Entrada**
```json
{ "nome": "Maria Silva", "email": "maria@exemplo.com", "senha": "umaSenhaForte123" }
```

**Saídas**

| Status | Quando | Corpo |
|--------|--------|-------|
| 201 | Sucesso | `{ "id": "<uuid>", "nome": "Maria Silva", "email": "maria@exemplo.com", "status": "PENDENTE" }` |
| 409 | E-mail já cadastrado | `{ "erro": "EMAIL_JA_CADASTRADO" }` |
| 422 | Validação falhou | `{ "erro": "VALIDACAO", "campos": { "senha": "minimo_10_caracteres" } }` |

A resposta nunca inclui `senha` nem `senha_hash`.

### `POST /api/usuarios/confirmacao`

**Entrada**
```json
{ "token": "<token recebido por e-mail>" }
```

**Saídas**

| Status | Quando | Corpo |
|--------|--------|-------|
| 200 | Token válido | `{ "status": "ATIVO" }` |
| 400 | Token inválido, expirado ou já usado | `{ "erro": "TOKEN_INVALIDO" }` |

---

## 5. Segurança

- **Hash de senha:** Argon2id com *pepper* (HMAC-SHA256 usando segredo vindo de variável de ambiente). O segredo nunca fica no repositório.
- **Token de confirmação:** 32 bytes aleatórios de gerador criptográfico, enviado em Base64URL. Apenas o hash SHA-256 é salvo.
- **Enumeração de contas:** o 409 só é aceitável neste fluxo por escolha de produto. Se isso mudar, a resposta passa a ser igual para todos os casos e a informação segue por e-mail.
- **Validação:** todas as entradas são validadas no servidor. Consultas ao banco sempre parametrizadas.
- **Rate limit:** no máximo 5 cadastros por hora por IP.
- **Logs:** nunca registrar senha, token nem corpo completo da requisição. E-mail aparece mascarado (`m***@exemplo.com`).
- **LGPD:** coletar apenas nome, e-mail e senha. Finalidade: criação e acesso à conta.
- **Transporte:** exigir HTTPS em produção.

---

## 6. Infraestrutura e banco

- Migração criando `usuarios` e `tokens_confirmacao`, com índice único em `usuarios.email` e índice em `tokens_confirmacao.token_hash`.
- Variáveis de ambiente: `PASSWORD_PEPPER`, `SMTP_URL` (ou chave do provedor de e-mail), `APP_BASE_URL` (para montar o link de confirmação).
- Sem cache nesta feature.
- Job opcional (diário) para remover usuários `PENDENTE` com mais de 7 dias sem confirmação.

---

## 7. Plano de testes

| ID | Tipo | Cenário | Cobre |
|----|------|---------|-------|
| T-1 | Unitário | Normalização do e-mail (maiúsculas e espaços) | CA-2, CA-4 |
| T-2 | Unitário | Validação de nome, e-mail e senha (valores limite) | CA-3, CA-4, CA-5 |
| T-3 | Unitário | Hash de senha difere da senha e verifica corretamente | CA-6 |
| T-4 | Unitário | Token gerado é aleatório e só o hash é persistido | CA-7 |
| T-5 | Integração | `POST /api/usuarios` com dados válidos retorna 201 e status `PENDENTE` | CA-1 |
| T-6 | Integração | Segundo cadastro com o mesmo e-mail (inclusive com caixa diferente) retorna 409 | CA-2 |
| T-7 | Integração | Corpo da resposta não contém senha nem hash | CA-6 |
| T-8 | Integração | Cadastro dispara exatamente 1 e-mail (fake de `EmailSender`) | CA-7 |
| T-9 | Integração | Confirmação com token válido ativa o usuário | CA-8 |
| T-10 | Integração | Token expirado, reutilizado e inexistente retornam 400 | CA-9 |
| T-11 | Integração | Usuário `PENDENTE` não autentica | CA-10 |
| T-12 | Falha | Falha no envio de e-mail: usuário é criado e o erro é registrado sem vazar dados | CA-7 |
| T-13 | Falha | Corpo malformado ou campos ausentes retornam 422 | CA-3, CA-4, CA-5 |
| T-14 | Segurança | Mais de 5 cadastros por hora no mesmo IP retornam 429 | Seção 5 |

**Rastreabilidade:** todo critério de aceite (CA-1 a CA-10) possui ao menos um teste.

---

## 8. Perguntas em aberto

- [x] Qual comprimento mínimo de senha? Resolvido: 10 caracteres.
- [x] Token vale por quanto tempo? Resolvido: 24 horas.
- [ ] O 409 revelando que o e-mail existe é aceitável para o produto? (Decisão atual: sim, por usabilidade. Revisar antes de produção.)

---

## Histórico

| Data | Mudança | Status |
|------|---------|--------|
| 2026-12-19 | Versão inicial | Approved |