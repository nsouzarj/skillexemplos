# 🚀 Catálogo de Skills para Agentes Inteligentes

Coleção de **Custom Skills** para agentes de desenvolvimento de software baseados em IA (compatível com Antigravity / Gemini Agentic Workflow; veja a seção de compatibilidade para usar no Claude Code). Este repositório centraliza diretrizes de arquitetura de soluções, design centrado em especificações, desenvolvimento orientado a specs (SDD) e geração automatizada de diagramas interativos.

---

## 🎯 Visão Geral do Ecossistema

As skills presentes neste workspace se complementam para cobrir todo o ciclo de vida do desenvolvimento de software, desde a concepção arquitetural até a entrega do código e documentação visual:

```mermaid
flowchart LR
    A[software-architect<br/><i>Arquitetura & Governança</i>] --> B[spec-driven-designer<br/><i>UI/UX, Tokens, Skins & Contratos</i>]
    B --> C[spec-driven-development<br/><i>SDD, TDD & Código</i>]
    C --> E[security<br/><i>Auditoria AppSec & DataSec</i>]
    A -.-> D[archify<br/><i>Diagramas Interativos HTML/SVG</i>]
    B -.-> D
    E -.-> A
```

### Artefatos que ligam as skills

| Skill | Gera | Usado por |
|-------|------|-----------|
| `software-architect` | `architecture.md`, ADRs em `docs/adr/`, `DIAGRAMS.md` | designer e SDD |
| `spec-driven-designer` | `specs/<feature>.design.md` | SDD |
| `spec-driven-development` | `specs/<feature>.spec.md`, testes e código | security |
| `security` | Relatório de auditoria | architect (retroalimenta decisões) |

O contrato de API é definido na design spec e **referenciado** (não duplicado) na spec SDD, que é a fonte da verdade quando já existir.

---

## 📦 Skills Disponíveis

### 1. 🏛️ `software-architect`

**Localização:** `.agents/skills/software-architect`
**Papel:** *Arquiteto de Soluções Senior / Principal Engineer*
Guia o desenho de sistemas **dimensionado ao porte do projeto** (pequeno, médio ou grande), aplicando:

- **Arquitetura de Software:** Padrões arquiteturais (Clean Architecture, Hexagonal, Monólito Modular, Microsserviços), desacoplamento, resiliência (timeouts, retries, rate limit) e ADRs.
- **Segurança (DevSecOps):** Hashing de senhas com **Argon2id + Pepper** (HMAC-SHA256, segredo de no mínimo 32 bytes em variável de ambiente, com versão do pepper para rotação), conformidade LGPD/GDPR, OAuth2/OIDC ou sessão com cookie `HttpOnly` conforme o caso, e OWASP Top 10.
- **Infraestrutura & Operações:** IaC, Docker/K8s, CI/CD e observabilidade, aplicados conforme o porte.
- **Seleção de Tecnologia:** Escolha pragmática focada no problema de negócio e na stack que a equipe domina, sem *Hype-Driven Development*.
- **Qualidade & Testes:** Pirâmide de Testes (Unitários, Integração, E2E) e análise estática.
- **Artefatos e Diagramas:** `architecture.md`, `tech-stack.md`, `security-plan.md`, `infra-plan.md`, `test-plan.md`, `deploy-plan.md`, ADRs e `DIAGRAMS.md` (Mermaid), sob pedido.

---

### 2. 🎨 `spec-driven-designer`

**Localização:** `.agents/skills/spec-driven-designer`
**Papel:** *Lead System & Product Designer*
Modela interfaces, design tokens, skins e contratos de API **antes** de qualquer implementação visual. Não se aplica a ajustes de estilo pontuais nem a bugs visuais simples.

- **Stack frontend:** detecta a stack do projeto e só pergunta ao usuário (React, Vue, Angular, Svelte, Vite, HTMX, HTML/CSS) quando ela não estiver definida.
- **API-first:** contratos OpenAPI/JSON Schema, com mapeamento de cada erro da API para a mensagem exibida na tela.
- **Estados:** de tela (`Carregando`, `Sucesso`, `Vazio` com dois casos, `Erro`, `Sem permissão`, `Não encontrado`, `Salvando`) e de componente (`Habilitado`, `Hover`, `Foco`, `Desabilitado`, `Carregando`, `Erro de validação`).
- **Tokens e skins (temas):** tokens semânticos, sem "magic numbers", com mínimo de skins Claro e Escuro, seletor visível, persistência da escolha e carregamento sem piscar o tema errado.
- **Acessibilidade:** WCAG AA, foco visível, ARIA, leitores de tela, perigo nunca indicado só por cor.
- **Responsividade mobile-first:** celular (< 480px), celular grande (480–767px), tablet (768–1023px), desktop (1024–1439px) e widescreen (≥ 1440px), com o comportamento de cada componente definido por faixa.
- **Componentes ricos:**
  * Tabelas com cabeçalho fixo, paginação (servidor ou cliente, definida na spec), escolha de colunas visíveis e versão para celular (cartões ou rolagem horizontal).
  * Exportação CSV, Excel e PDF que respeita filtros e permissões, roda no servidor para volumes grandes e neutraliza *CSV injection*.
  * Busca sempre visível e filtros com chips de filtros ativos.
  * Diálogo de confirmação apenas para ações destrutivas (`alertdialog`, foco inicial em Cancelar, botão de excluir vermelho com ícone e texto).
- **Artefato Gerado:** `specs/<feature>.design.md` (fluxo, estados, componentes, contrato de API, validações, tokens por skin, responsividade, acessibilidade, mensagens em pt-BR e checklist de conclusão). Um exemplo completo está em `EXAMPLE.design.md`, na pasta da skill.

---

### 3. 🧪 `spec-driven-development`

**Localização:** `.agents/skills/spec-driven-development`
**Papel:** *Engenheiro de Software Guiado por SDD*
Impõe a metodologia **Spec-Driven Development** (SDD) através de uma regra de ouro: **nenhum código de implementação é escrito antes da aprovação de uma especificação (`specs/<feature>.spec.md`)**. Bugs triviais, ajustes cosméticos e refactors sem mudança de comportamento ficam fora do fluxo.

- **Fase 1 (SPEC):** Criação de `specs/<feature>.spec.md` com status `Draft` ou `Approved`, critérios de aceite numerados, fora de escopo, modelo de dados, contrato de API, segurança, infraestrutura, plano de testes com rastreabilidade e perguntas em aberto. Aguarda aprovação explícita do usuário.
- **Fase 2 (Test-First):** Testes baseados na especificação, **executados** para confirmar que falham pelo motivo certo (*Red*).
- **Fase 3 (Implementação):** Código mínimo para passar os testes, execução dos testes (*Green*) e refatoração com os testes verdes, sem *Scope Creep*.
- **Mudança de spec:** se algo não previsto surgir, para, atualiza a spec, volta para `Draft` e pede nova aprovação.
- **Comandos Aceitos:**
  * `@spec create <feature>`: Cria o rascunho da especificação.
  * `@spec validate [arquivo]`: Confere se cada critério de aceite tem teste, lacunas de segurança/infra e contradições, com achados por severidade.
  * `@spec implement [arquivo]`: Gera o código a partir de uma SPEC `Approved`; se não houver, ou houver várias, pergunta qual usar.
- Um exemplo completo está em `EXAMPLE.spec.md`, na pasta da skill.

---

### 4. 🛡️ `security`

**Localização:** `.agents/skills/security`
**Papel:** *Auditor Sênior Especialista em Segurança de Software (AppSec & DataSec)*
Atua em modo estritamente consultivo e defensivo para auditar o código-fonte, camadas web e bancos de dados:

- **Camada Web:** Análise de cabeçalhos (CORS, CSP, HSTS), cookies de sessão (`HttpOnly`, `Secure`, `SameSite`) e vetores web (XSS, CSRF, SSRF, Path Traversal, Open Redirect).
- **Camada de Código & Aplicação:** Controle de acesso/autorização (BOLA/IDOR), validação de entradas não confiáveis, detecção de segredos hardcoded, criptografia adequada e prevenção de vazamento de dados em logs/erros.
- **Camada de Banco de Dados (SQL & NoSQL):** Injeções (SQL/NoSQL/ORM Injection), uso indevido de *raw queries*, vazamento de dados sensíveis em queries públicas e boas práticas transacionais/permissões.
- **Regras Operacionais Rígidas:**
  * **Modo Consultivo (Read-Only):** Não altera código diretamente; propõe correções e exemplos didáticos.
  * **Triagem de Falsos Positivos:** Identifica e descarta alertas mitigados pelo contexto.
  * **100% Defensivo:** Não fornece exploits ou payloads ofensivos funcionais.
- **Artefato Gerado:** Relatório de Auditoria estruturado com Resumo Executivo, Vulnerabilidades Confirmadas (com CWE, severidade e sugestão de correção), Análise de Falsos Positivos e Recomendações de Hardening.
- **Comandos Aceitos:**
  * `@security audit <alvo>`: Inicia auditoria de segurança completa no arquivo, diretório ou módulo especificado.
  * `@security triage`: Executa triagem e detalhamento de falsos positivos em apontamentos anteriores.

---

### 5. 📊 `archify`

**Localização:** `.agents/skills/archify`
**Papel:** *Gerador de Diagramas Interativos em HTML/SVG*
Cria diagramas standalone de alta fidelidade a partir de especificações JSON validadas ou convertendo trechos Mermaid:

- **Tipos de Diagramas:**

  | Tipo           | Finalidade Principal                                                     |
  | -------------- | ------------------------------------------------------------------------ |
  | `architecture` | Componentes, serviços, fronteiras de segurança/cloud, infraestrutura     |
  | `workflow`     | Processos operacionais, aprovações, CI/CD, runbooks                      |
  | `sequence`     | Cadeias de chamadas de API, rastreamento assíncrono, ciclo de requisição |
  | `dataflow`     | Pipelines de dados, ETL/ELT, linhagem e governança                       |
  | `lifecycle`    | Máquinas de estados, transições, retries e estados terminais             |

- **Recursos do Visualizador:** Suporte a temas Dark/Light, pan/zoom, busca, foco de nós, trace de animação (`trace motion`) e exportação direta em PNG, JPEG, WebP, SVG e WebM.
- **Validação Rigorosa:** Verificação formal com `node bin/archify.mjs validate <tipo> <spec.json> --quality showcase`.

---

## 📂 Estrutura de Pastas

```
.
├── .agents/
│   └── skills/
│       ├── archify/                    # Gerador de diagramas interativos HTML/SVG
│       │   ├── bin/                    # CLI do archify (doctor, validate, deliver)
│       │   ├── schemas/                # Schemas JSON dos diagramas
│       │   ├── examples/               # Exemplos de diagramas para referência
│       │   └── SKILL.md                # Instruções da skill archify
│       ├── security/                   # Auditoria de segurança (AppSec, Web e Bancos de Dados)
│       │   └── SKILL.md                # Instruções da skill security
│       ├── software-architect/         # Diretrizes de arquitetura e governança
│       │   └── SKILL.md                # Instruções da skill software-architect
│       ├── spec-driven-designer/       # Modelagem de UI/UX, tokens, skins e contratos
│       │   ├── SKILL.md                # Instruções da skill spec-driven-designer
│       │   └── EXAMPLE.design.md       # Exemplo de design spec (listagem de usuários)
│       └── spec-driven-development/    # Metodologia SDD e TDD
│           ├── SKILL.md                # Instruções da skill spec-driven-development
│           └── EXAMPLE.spec.md         # Exemplo de spec (cadastro de usuário)
└── README.md                           # Documentação do repositório
```

> O nome da pasta de cada skill deve coincidir com o campo `name` do frontmatter do `SKILL.md`.

---

## 🛠️ Como Utilizar no Workspace

### Antigravity IDE
Quando este workspace estiver aberto no ambiente do agente, as skills dentro de `.agents/skills/` são detectadas automaticamente.

### Claude Code
O Claude Code procura skills em `.claude/skills/` (projeto) ou `~/.claude/skills/` (pessoal). Para usar este catálogo, copie ou crie um link das pastas de `.agents/skills/` para `.claude/skills/`, mantendo a estrutura `<nome-da-skill>/SKILL.md`. Os comandos `@spec ...` e `@security ...` funcionam como convenção textual definida nos `SKILL.md`; a ativação automática depende do campo `description` de cada skill.

### Exemplos de Prompts para Acionar as Skills

1. **Desenho Arquitetural:**

   > *"Atue com a skill `software-architect` para desenhar a arquitetura de uma plataforma de pagamentos distribuída com alta disponibilidade."*

2. **Design de Telas e Contratos de API:**

   > *"Use a skill `spec-driven-designer` para planejar a tela de dashboard financeiro com tabela de transações e filtros."*
   > *(Gera `specs/<feature>.design.md`; revise e aprove antes de implementar)*

3. **Criação de Features via SDD:**

   > *"@spec create Autenticação e Gestão de Usuários"*
   > *(Aguarde a spec, revise, aprove e depois solicite `@spec implement`)*

4. **Auditoria de Segurança (AppSec & DataSec):**

   > *"Atue com a skill `security` para realizar uma auditoria técnica de segurança no módulo de autenticação e nas queries SQL."*

5. **Geração de Diagramas Interativos:**

   > *"Utilize a skill `archify` para gerar um diagrama interativo de arquitetura dos nossos microsserviços."*

---

## 📄 Licença

Este repositório é distribuído sob a licença **MIT**. Consulte os arquivos individuais de cada skill para mais detalhes.
