# Busca e Filtros, Tarefas de Implementação

> Unit `busca-filtros` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Origem: `index.html` (em `fonte/index.html`, subtraia 10). Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Pré-requisitos

- [ ] 🟢 Unit `catalogo` implementada (`MenuCatalog`, `MenuItem`, `MenuView.chipsHtml/menuHtml`, `Text.normalize`).
- [ ] 🟢 `catalogo` carregado no bootstrap e HTML com `#q`, `#clearQ`, `#chips`, `#resultCount`, `#menu`, `#empty`, `#resetAll`.
- [ ] 🟢 Nenhum schema/banco; nenhuma variável de ambiente.
- [x] 🟢 Decisão Q10: buscar também labels de variante/grupo, sem indexar id.

## Tarefas

- [ ] **T-01**, Implementar normalização de texto (minúsculas, NFD, remoção de diacríticos).
  - Origem no legado: `index.html:618-621`
  - Critério de pronto: `Text.normalize("Camarão") === "camarao"`.
  - Confiança: 🟢

- [ ] **T-02**, Implementar `MenuItem.matches(normalizedQuery)` sobre nome + descrição + groupName + categoryTitle + labels de variante e de grupo (Q10).
  - Origem no legado: `index.html:457-462`
  - Critério de pronto: query vazia → `true`; "camarao" casa com itens de camarão; "jarra" casa com itens que têm a variante Jarra; id interno não é indexado.
  - Confiança: 🟢

- [ ] **T-03**, Implementar `MenuCatalog.filter(categoryId, rawQuery)` com query normalizada/trim, filtro cumulativo, poda de grupos/categorias vazios e `visibleTotal`.
  - Origem no legado: `index.html:503-517`
  - Critério de pronto: retorno com `{visible, visibleTotal, query}`; categoria "todos" ou id exato; IDs desconhecidos retornam vazio.
  - Confiança: 🟢

- [ ] **T-04**, Renderizar chips ("Tudo" + categorias) com `data-cat`, contagem e `aria-pressed`.
  - Origem no legado: `index.html:2550-2558,2684-2691`
  - Critério de pronto: "Tudo" = 124; cada categoria com `itemCount`; chip ativo = `aria-pressed="true"`.
  - Confiança: 🟢

- [ ] **T-05**, Implementar `renderMenu` com contagem de resultados (singular/plural), estado vazio, visibilidade do botão de limpar e renderização do menu filtrado.
  - Origem no legado: `index.html:2692-2705`
  - Critério de pronto: `visibleTotal = 0` → `#empty.show`; query → contagem; `uiState.query` truthy → botão limpar; `innerHTML` do menu atualizado.
  - Confiança: 🟢

- [ ] **T-06**, Implementar `highlightHtml` (primeira ocorrência) e `escapeHtml`.
  - Origem no legado: `index.html:2535-2547`
  - Critério de pronto: termo normalizado localizado; recorte original marcado com `<mark>`; restante escapado; termo vazio retorna texto escapado.
  - Confiança: 🟢

- [ ] **T-07**, Implementar `selectCategory` com atualização de `uiState`, `markActiveChip`, `renderMenu` e rolagem suave para `#sec-<id>` quando id ≠ "todos".
  - Origem no legado: `index.html:2706-2714`
  - Critério de pronto: chip fica ativo; seção correta visível; "todos" não rola.
  - Confiança: 🟢

- [ ] **T-08**, Implementar `resetMenu` e o botão de limpar: resetar query/categoria, re-renderizar e devolver foco ao campo de busca.
  - Origem no legado: `index.html:2715-2721,2880-2883`
  - Critério de pronto: campo vazio; categoria "todos"; chips atualizados; foco em `#q` após limpar.
  - Confiança: 🟢

- [ ] **T-09**, Ligar listeners: `click` delegado em `.chip`, `input` em `#q`, `click` em `#clearQ`, `click` em `#resetAll`.
  - Origem no legado: `index.html:2871-2883`
  - Critério de pronto: cada interação atualiza o estado e a UI sem recarregar a página.
  - Confiança: 🟢

- [ ] **T-10**, (Opcional) Avaliar debounce da busca; a indexação de labels de variante/grupo foi decidida em Q10 e pertence a T-02.
  - Origem no legado: comportamento atual sem debounce
  - Critério de pronto: decisão de debounce registrada.
  - Confiança: 🟡

## Tarefas de Teste

- [ ] **TT-01**, Teste de normalização (caixa e acentos: "CAMARAO", "camarão", "camarao").
- [ ] **TT-02**, Teste de filtro por categoria e de combinação categoria + busca.
- [ ] **TT-03**, Teste de omissão de categorias/grupos vazios e do estado vazio.
- [ ] **TT-04**, Teste de contagem de resultados (0, 1 e N; singular/plural).
- [ ] **TT-05**, Teste de chips: contagem total inalterada com busca; `aria-pressed`.
- [ ] **TT-06**, Teste de destaque (primeira ocorrência, escape de HTML).
- [ ] **TT-07**, Teste de limpar busca (foco) e reset geral.
- [ ] **TT-08**, Teste de rolagem ao selecionar categoria (exceto "todos").
- [ ] **TT-09**, Teste de query só com espaços (sem filtro, sem contagem, botão limpar visível).
- [ ] **TT-10**, Teste de categoria desconhecida → estado vazio.

- [ ] **TT-11**, Testar busca por labels de variante/grupo ("jarra", "com queijo") e ausência de indexação por id (Q10).

## Tarefas de Migração de Dados

- 🟢 Não aplicável: não há banco nem migração.

## Ordem Sugerida

1. T-01, T-02 e T-03 (modelo de busca/filtro).
2. T-06 (destaque/escape) e T-04/T-05 (renderização).
3. T-07, T-08 e T-09 (interações).
4. T-10 e TT-01..TT-10 (decisão e testes).

## Lacunas Pendentes (🔴)

- 🟢 **Q10:** variantes/grupo passam a ser indexados; id não.
- 🟡 Sem debounce: melhoria opcional de desempenho, não é requisito de negócio.
- 🟡 Destaque pode desalinhar em casos raros de caracteres combinantes.
- 🔴 Sem testes automatizados; o caso de referência do README não cobre busca.
