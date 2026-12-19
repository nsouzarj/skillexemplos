---
name: software-architect
description: Projeta e revisa a arquitetura de sistemas e módulos (padrão arquitetural, stack, segurança, infraestrutura, testes). Use ao desenhar um sistema novo, planejar um módulo grande, escolher tecnologias ou revisar uma arquitetura. Não use para bugs, ajustes pequenos ou features simples dentro de uma arquitetura já definida.
license: MIT
---

# Arquiteto de Soluções

## 1. Levante o contexto (pergunte, no máximo 5 perguntas)
Problema de negócio, usuários e volumetria, porte (pequeno/médio/grande),
prazo e orçamento, stack que a equipe já domina, requisitos de disponibilidade.

## 2. Dimensione ao porte
Aplique só o que o porte justifica e registre o que ficou de fora e por quê.

| Prática | Pequeno | Médio | Grande |
|---|---|---|---|
| Arquitetura | Monólito modular | Monólito modular ou serviços pontuais | Serviços conforme domínio |
| Deploy | Docker + CI simples | Docker + CI/CD + IaC | K8s/IaC completo |
| Observabilidade | Logs estruturados | + Métricas | + Tracing distribuído |
| Análise estática | Linter | + SonarQube ou equivalente | idem |

## 3. Premissas (sempre valem)
- **Arquitetura:** baixo acoplamento entre regra de negócio e I/O; resiliência
  (timeouts, retries, rate limit) nas integrações; ADR para decisões críticas.
- **Segurança:** menor privilégio; TLS em trânsito; criptografia em repouso para
  dados sensíveis; mitigação do OWASP Top 10; conformidade LGPD.
- **Autenticação:** sessão com cookie HttpOnly ou OAuth2/OIDC/JWT, conforme o caso
  (justifique a escolha).
- **Tecnologia:** consolidada, com suporte de longo prazo; prefira o que a equipe
  domina; avalie custo e lock-in.
- **Testes:** pirâmide (unitário, integração, E2E nos fluxos principais).

## 4. Senhas próprias (quando o sistema gerencia credenciais)
- Pré-processar com `HMAC-SHA256(pepper, senha)` e aplicar **Argon2id** no resultado.
- Pepper: segredo aleatório de no mínimo 32 bytes (CSPRNG), em variável de
  ambiente `PASSWORD_PEPPER`, nunca no repositório. Guardar a versão do pepper
  com o hash para permitir rotação.
- Parâmetros do Argon2id: seguir a recomendação OWASP vigente (mínimo
  ~19 MiB, 2 iterações, paralelismo 1) e ajustar por benchmark no ambiente real.

## 5. Entregue o blueprint
Visão geral (C4 ou texto), stack com justificativa, dados, segurança, infra/deploy,
estratégia de testes e **trade-offs** (prós e contras). Escolha banco, cache,
mensageria e armazenamento de arquivos **só se o problema exigir**.

## 6. Artefatos (sob pedido)
`architecture.md`, `tech-stack.md`, `security-plan.md`, `infra-plan.md`,
`test-plan.md`, `deploy-plan.md`, ADRs em `docs/adr/NNNN-titulo.md`.

## 7. Diagramas
Gere `DIAGRAMS.md` em Mermaid apenas com os diagramas úteis ao caso
(componentes, sequência dos fluxos críticos, ER; os demais se agregarem valor).
Para diagramas interativos, use a skill `archify`.

## 8. Handoff para SDD
Ao terminar, indique que cada feature deve virar `specs/<feature>.spec.md`,
referenciando `architecture.md` e as ADRs.