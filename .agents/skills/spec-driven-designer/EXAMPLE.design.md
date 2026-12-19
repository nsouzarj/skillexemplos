# Design Spec: Listagem de Usuários

**Feature:** `listagem-usuarios`
**Arquivo:** `specs/listagem-usuarios.design.md`
**Spec relacionada:** `specs/listagem-usuarios.spec.md`
**Stack frontend:** React (confirmada com o usuário)
**Última atualização:** 2026-12-19

> Este arquivo é um exemplo de referência para a skill `spec-driven-designer`.
> Copie a estrutura, troque o conteúdo e mantenha o mesmo nível de detalhe.

---

## 1. Fluxo e jornada

**Objetivo:** uma pessoa administradora consulta, filtra, exporta e exclui usuários cadastrados.

**Jornada principal**
1. Abre `/usuarios`: vê a tela em **Carregando**.
2. Lista carregada: vê a tabela paginada (**Sucesso**).
3. Busca por nome ou e-mail e filtra por status.
4. Escolhe quais colunas exibir.
5. Exporta o resultado filtrado (CSV, Excel ou PDF).
6. Seleciona "Excluir" em uma linha: confirma ou cancela no diálogo.

**Fora de escopo:** criação e edição de usuário (specs próprias), perfis de permissão detalhados.

---

## 2. Estados

### Estados da tela

| Estado | Quando | O que aparece |
|--------|--------|---------------|
| Carregando | Primeira carga ou troca de página | Esqueleto da tabela (linhas cinzas), `aria-busy="true"` |
| Sucesso | Dados retornados | Tabela, paginação e contador ("1–20 de 134") |
| Vazio: sem dados | Nenhum usuário cadastrado | Ilustração simples e texto "Nenhum usuário cadastrado ainda." |
| Vazio: sem resultados | Filtro/busca sem retorno | Texto "Nenhum resultado para os filtros aplicados." e botão "Limpar filtros" |
| Erro | Falha na API (5xx, rede) | Mensagem "Não foi possível carregar os usuários." e botão "Tentar novamente" |
| Sem permissão | API retorna 403 | Mensagem "Você não tem acesso a esta página." |
| Salvando | Exclusão em andamento | Botão do diálogo com indicador, tabela com `aria-busy="true"` |

### Estados de componente

| Componente | Estados |
|------------|---------|
| Botão | Habilitado, Hover, Foco, Desabilitado, Carregando |
| Campo de busca | Vazio, Preenchido, Foco |
| Linha da tabela | Normal, Hover, Selecionada, Em exclusão (esmaecida) |

---

## 3. Componentes

### `UserTable`
| Prop | Tipo | Descrição |
|------|------|-----------|
| `rows` | `Usuario[]` | Linhas da página atual |
| `columns` | `ColunaConfig[]` | Colunas disponíveis e visibilidade |
| `loading` | `boolean` | Mostra o esqueleto |
| `onDelete` | `(id: string) => void` | Abre o diálogo de exclusão |
| `page`, `pageSize`, `total` | `number` | Paginação feita **no servidor** |

- Cabeçalho fixo (`position: sticky`) durante a rolagem vertical.
- Colunas: Nome, E-mail, Status, Criado em, Ações. "Ações" nunca pode ser ocultada.
- Padrão de colunas visíveis: Nome, E-mail, Status, Ações. A escolha é lembrada por usuário.

### `SearchBar`
- Sempre visível, acima da tabela, com `role="search"`.
- Busca por nome ou e-mail com *debounce* de 300 ms.

### `FilterPanel`
- Filtro de Status (`PENDENTE`, `ATIVO`) e de intervalo de datas de criação.
- Filtros ativos aparecem como *chips* removíveis abaixo da busca.

### `ColumnPicker`
- Botão "Colunas" abre um menu com caixas de seleção. Mínimo de 1 coluna além de "Ações".

### `ExportMenu`
- Opções: CSV, Excel, PDF. Exporta o resultado **com os filtros atuais**, no servidor.
- Desabilitado quando não há resultados ou quando a pessoa não tem permissão.

### `ConfirmDeleteDialog`
- `role="alertdialog"`, título "Excluir usuário?" e texto "Maria Silva (maria@exemplo.com) será excluída. Esta ação não pode ser desfeita."
- Botões: **Cancelar** (`color-neutral`, foco inicial) e **Excluir** (`color-danger`, ícone de lixeira + texto).
- Fecha com Esc ou clique em Cancelar. Excluir só fecha após resposta da API.

### `SkinSwitcher`
- Menu no cabeçalho (ícone de tema) com: Sistema, Claro, Escuro.

---

## 4. Contrato de API

### `GET /api/usuarios`

**Parâmetros:** `page` (padrão 1), `pageSize` (padrão 20, máx. 100), `q` (busca), `status`, `criadoDe`, `criadoAte`, `ordenarPor` (`nome` | `email` | `criadoEm`), `ordem` (`asc` | `desc`).

**200**
```json
{
  "itens": [
    { "id": "2f6c1c9e-...", "nome": "Maria Silva", "email": "maria@exemplo.com",
      "status": "ATIVO", "criadoEm": "2026-11-02T14:30:00Z" }
  ],
  "page": 1, "pageSize": 20, "total": 134
}
```

### `DELETE /api/usuarios/{id}` → `204` sem corpo.

### `GET /api/usuarios/exportacao?formato=csv|xlsx|pdf&<mesmos filtros>`
Retorna o arquivo. Exportação acima de 10.000 linhas é recusada com `413`.

### Mapeamento de erros para a tela

| Resposta | Exibição |
|----------|----------|
| 400 | "Filtro inválido." (sob o filtro) |
| 403 | Estado **Sem permissão** |
| 404 (ao excluir) | Aviso "Usuário já foi removido." e atualização da lista |
| 413 (exportação) | "Resultado grande demais. Aplique filtros e tente de novo." |
| 5xx / rede | Estado **Erro** (na carga) ou aviso temporário (em ações) |

**Mock vazio:** `{ "itens": [], "page": 1, "pageSize": 20, "total": 0 }`

---

## 5. Validações de entrada

| Campo | Regra | Mensagem |
|-------|-------|----------|
| Busca (`q`) | Máx. 100 caracteres, espaços nas pontas removidos | "Busca muito longa." |
| Criado de/até | Formato de data válido; "de" não pode ser posterior a "até" | "Intervalo de datas inválido." |
| Colunas visíveis | Ao menos 1 coluna de dados | "Mantenha ao menos uma coluna." |

---

## 6. Tokens e skins

Os componentes usam só tokens semânticos. Skins disponíveis: **Claro** e **Escuro**. Padrão: a do sistema (`prefers-color-scheme`).

### Cores

| Token | Claro | Escuro |
|-------|-------|--------|
| `color-surface` | `#FFFFFF` | `#121212` |
| `color-surface-alt` (cabeçalho da tabela) | `#F3F4F6` | `#1E1E1E` |
| `color-text` | `#1A1A1A` | `#F3F4F6` |
| `color-text-muted` | `#4B5563` | `#9CA3AF` |
| `color-border` | `#D1D5DB` | `#374151` |
| `color-primary` | `#1D4ED8` | `#60A5FA` |
| `color-on-primary` | `#FFFFFF` | `#121212` |
| `color-danger` | `#B91C1C` | `#F87171` |
| `color-on-danger` | `#FFFFFF` | `#121212` |
| `color-neutral` | `#4B5563` | `#9CA3AF` |
| `color-on-neutral` | `#FFFFFF` | `#121212` |
| `color-focus-ring` | `#1D4ED8` | `#93C5FD` |

> Os contrastes foram escolhidos para atender WCAG AA (4,5:1 para texto). Confirme com uma ferramenta de contraste antes de publicar.

### Tipografia, espaçamento e bordas (iguais nas duas skins)

| Token | Valor |
|-------|-------|
| `font-family-base` | `system-ui, sans-serif` |
| `font-size-sm / md / lg` | 14px / 16px / 20px |
| `space-1 / 2 / 3 / 4 / 6` | 4 / 8 / 12 / 16 / 24 px |
| `radius-sm / md` | 4px / 8px |
| `border-width` | 1px |

### Seletor de skin
- **Onde:** menu `SkinSwitcher` no cabeçalho, presente em todas as telas.
- **Persistência:** escolha salva no navegador (e no perfil, quando a pessoa está logada).
- **Carregamento:** a skin é aplicada antes da primeira renderização, para não piscar o tema errado.

---

## 7. Responsividade (mobile-first)

| Faixa | Largura | Comportamento |
|-------|---------|---------------|
| Celular | < 480px | Tabela vira **lista de cartões** (nome, e-mail, status). Busca no topo, filtros em painel deslizante. Menu lateral recolhido (botão de menu). |
| Celular grande | 480–767px | Igual ao celular, com cartões em 2 linhas de informação. |
| Tablet | 768–1023px | Tabela com rolagem horizontal e primeira coluna fixa. Filtros em painel. |
| Desktop | 1024–1439px | Tabela completa. Filtros visíveis acima da tabela. Menu lateral fixo. |
| Widescreen | ≥ 1440px | Igual ao desktop, com largura máxima de 1280px centralizada. |

---

## 8. Acessibilidade

- **Tabela:** semântica `<table>` com `<th scope="col">`. Ordenação indicada com `aria-sort`.
- **Teclado:** ordem de tabulação: busca, filtros, colunas, exportar, tabela, paginação. Foco sempre visível (`color-focus-ring`, 2px).
- **Diálogo de exclusão:** `role="alertdialog"`, foco inicial em Cancelar, foco volta ao botão "Excluir" da linha ao fechar, Esc fecha.
- **Perigo não depende só de cor:** o botão Excluir tem ícone de lixeira e texto.
- **Leitor de tela:** contador de resultados em região `aria-live="polite"`. Estados Carregando e Erro anunciados.
- **Alvos de toque:** mínimo de 44×44px no celular.
- **Movimento:** esqueleto de carregamento sem animação quando `prefers-reduced-motion` estiver ativo.

---

## 9. Mensagens (pt-BR)

| Chave | Texto |
|-------|-------|
| `usuarios.vazio` | Nenhum usuário cadastrado ainda. |
| `usuarios.semResultados` | Nenhum resultado para os filtros aplicados. |
| `usuarios.erroCarga` | Não foi possível carregar os usuários. |
| `usuarios.semPermissao` | Você não tem acesso a esta página. |
| `usuarios.excluir.titulo` | Excluir usuário? |
| `usuarios.excluir.corpo` | {nome} ({email}) será excluído. Esta ação não pode ser desfeita. |
| `usuarios.excluir.sucesso` | Usuário excluído. |

---

## 10. Critérios de conclusão do design

- [ ] Todos os estados da seção 2 têm visual definido nas duas skins.
- [ ] Contraste AA verificado para todos os pares de tokens.
- [ ] Contrato de API conferido contra a spec `listagem-usuarios.spec.md`.
- [ ] Comportamento definido em cada faixa de largura.
- [ ] Exportação respeita filtros, permissão e limite de linhas.

---

## Histórico

| Data | Mudança |
|------|---------|
| 2026-12-19 | Versão inicial |
