---
name: spec-driven-development
description: Aplica Spec-Driven Development (SDD) ao criar ou alterar funcionalidades. Use quando o usuário pedir uma nova feature, sistema, endpoint, módulo ou mudança de comportamento, ou usar @spec. Cria e valida uma spec aprovada antes de escrever código, depois testes primeiro e implementação mínima. Não use para bugs triviais, ajustes de texto/estilo ou refactors sem mudança de comportamento.
license: MIT
---

# Spec-Driven Development

Local das specs: `specs/<feature>.spec.md`. Status no topo: `Draft` ou `Approved`.

## Regra de ouro
Não escreva código de implementação sem spec com status `Approved`.
Exceção: bug trivial, ajuste cosmético ou refactor sem mudança de
comportamento. Nesses casos, avise que está pulando o fluxo e siga.

## Fase 1: Spec
1. Se o pedido for vago, faça no máximo 3 perguntas objetivas. Depois proponha.
2. Escreva a spec com estas seções. Se uma não se aplica, escreva "N/A: motivo".
   - Objetivo e critérios de aceite (numerados: CA-1, CA-2...)
   - Fora de escopo
   - Modelo de dados e premissas arquiteturais
   - Contrato de API/interfaces (entradas, saídas, erros)
   - Segurança (auth, validação, dados pessoais/LGPD)
   - Infra e banco (migrações, cache, configuração)
   - Plano de testes (cada CA ligado a pelo menos um teste; inclua falhas)
   - Perguntas em aberto
3. Pare e peça aprovação explícita. Só então mude o status para `Approved`.

## Fase 2: Testes (Red)
Detecte a stack e o framework de testes do projeto. Escreva os testes da spec,
**execute-os** e confirme que falham pelo motivo certo.

## Fase 3: Implementação (Green + Refactor)
Escreva o mínimo para passar, **execute** os testes e depois refatore com
os testes verdes. Não adicione nada fora da spec.

## Mudança de spec durante a implementação
Se surgir algo não previsto, pare, proponha a atualização da spec, volte
para `Draft` e peça nova aprovação.

## Comandos
- `@spec create <feature>`: cria o rascunho (Fase 1).
- `@spec validate [arquivo]`: confere se cada CA tem teste, se há lacunas de
  segurança/infra e contradições. Responde com lista de achados por severidade.
- `@spec implement [arquivo]`: exige spec `Approved`. Se não houver, ou se
  houver várias, pergunte qual usar. Execute as Fases 2 e 3.