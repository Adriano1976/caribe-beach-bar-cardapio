# Relatório de Confiança — caribe-beach-bar-cardapio

> Gerado pelo **Revisor** (Reversa 1.3.7) em 2026-12-17
> Escopo da contagem: todos os artefatos Markdown gerados em `_reversa_sdd/` (units, globais e transversais). A contagem é por ocorrência de marcador em linhas de afirmação; linhas de cabeçalho, legendas da escala e code fences são excluídas.
> Validação: as **13 perguntas** de `questions.md` foram respondidas pelo usuário em 2026-12-17 e as decisões foram incorporadas às specs.

---

## Resumo Geral

| Nível | Quantidade | Percentual |
|---|---|---|
| 🟢 CONFIRMADO | 1.968 | 90,23% |
| 🟡 INFERIDO   | 206 | 9,45% |
| 🔴 LACUNA     | 7 | 0,32% |
| **Total**     | **2.181** | **100,00%** |

**Confiança geral:** **95,0%** (soma de 🟢 + metade dos 🟡).

> **Specs (units + globais):** 1.167 🟢 · 112 🟡 · 5 🔴 · total 1.284 · **95,2%**.
> **Artefatos transversais** (arquitetura, domínio, C4, ERD, ADRs, dicionário, máquinas, permissões, análises, fluxogramas, inventário, dependências e soul): 801 🟢 · 94 🟡 · 2 🔴 · total 897 · **94,5%**.

---

## Por Spec (units)

| Spec | 🟢 | 🟡 | 🔴 | Confiança |
|---|---|---|---|---|
| `catalogo/` | 136 | 4 | 1 | 97,9% |
| `busca-filtros/` | 117 | 11 | 1 | 95,0% |
| `detalhe-item/` | 123 | 9 | 0 | 96,6% |
| `sacolinha/` | 143 | 16 | 0 | 95,0% |
| `pedido-whatsapp/` | 152 | 19 | 0 | 94,4% |
| `identidade-contato/` | 109 | 10 | 2 | 94,2% |
| `acessibilidade-navegacao/` | 122 | 17 | 0 | 93,9% |
| `empacotamento-publicacao/` | 128 | 12 | 0 | 95,7% |
| **Subtotal units** | **1.030** | **98** | **4** | **95,3%** |

## Por Spec (globais)

| Spec | 🟢 | 🟡 | 🔴 | Confiança |
|---|---|---|---|---|
| `user-stories/consulta-ao-cardapio.md` | 32 | 4 | 0 | 94,4% |
| `user-stories/pedido-pelo-whatsapp.md` | 37 | 7 | 0 | 92,0% |
| `traceability/code-spec-matrix.md` | 34 | 2 | 1 | 94,6% |
| `traceability/spec-impact-matrix.md` | 34 | 1 | 0 | 98,6% |
| **Subtotal globais** | **137** | **14** | **1** | **94,7%** |

---

## Lacunas Pendentes 🔴

Itens que permaneceram sem confirmação após a revisão (7 marcadores em 5 temas):

### Operação e catálogo
- **Preços a conferir item a item** — Q2 confirmou a fonte (transcrição do cardápio físico), mas os preços ainda aguardam conferência contra o cardápio físico, especialmente variantes de pastéis (evidência: `catalogo/tasks.md` T-12; `questions.md` Q2).

### Identidade e contato
- **Confirmação oficial de endereço/horários/telefone pelo restaurante** — Q9 decidiu não exibir esses dados por enquanto; a confirmação oficial permanece pendente (evidência: `identidade-contato/requirements.md` e `tasks.md`; `questions.md` Q9).

### Qualidade e operação
- **Testes automatizados inexistentes** — apenas o caso de referência manual do README (R$ 169,00); as specs listam testes a criar (evidência: `busca-filtros/tasks.md`; `code-spec-matrix.md`).
- **Sem registro de data/versão do cardápio** — os dados vivem em `MENU_DATA` e mudam por edição do HTML; não há versionamento/registro de versão (evidência: `data-dictionary.md`; `questions.md` Q2).
- **Sem deep link/histórico de overlays** — detalhe e sacolinha não alteram URL/histórico; o botão Voltar do navegador não fecha o overlay (evidência: `state-machines.md`). Não foi objeto de pergunta e não é requisito confirmado.

### Pendências de validação registradas fora dos 🔴
- **Formato da mensagem** — Q12: não validado formalmente pelo atendimento; tratado como contrato vigente, com validação recomendada na entrega e versionamento de mudanças.
- **README × artefato base64** — BR-44/BR-45 e Q8: correções recomendadas, não aplicadas porque `allowLegacyEdits=false`.
- **Dados oficiais de contato** — Q9: o texto de pesquisa em `docs/informacoes-coletadas.md` não é confirmado.

---

## Validação das Matrizes

- 🟢 `code-spec-matrix.md`: 8 units conferidas; 24 arquivos canônicos + 1 contrato + 3 globais; cobertura de arquivos do legado verificada em **141 de 201 (≈70,1%)**; 60 arquivos sem unit são material de origem/pesquisa ou imagem não referenciada.
- 🟢 `spec-impact-matrix.md`: dependências reais conferidas; seção 7 registra as mudanças de alvo para Q1–Q13.
- 🟢 Nenhuma unit de `surface.json.modules`/`features` ficou faltante; todas as 8 foram geradas e revisadas.
- 🟢 `modules.json`, `surface.json` e `state.json` validados como JSON.
- 🟢 Regressão semântica: `_reversa_forward/` não existe (projeto sem ciclo forward); não há watch items/regression-watch a verificar. Não há `_reversa_sdd/addenda/` para reconciliar.

---

## Recomendações

- [ ] **P0 — Build reproduzível (Q1):** criar script que gere `index.html` raiz a partir de `fonte/index.html` + `assets/` (base64, favicon, OG) e validar equivalência em CI; nunca editar a raiz como fonte.
- [ ] **P0 — Publicação restrita (Q4):** publicar apenas os arquivos do cardápio (`index.html`, `og-cover.jpg`, `favicon-logo.png`) ou bloquear `fonte/`, `fotos-originais/` e `docs/` no deploy.
- [ ] **P0 — Corrigir README no repositório legado** (fora do Reversa; `allowLegacyEdits=false`): explicar fonte × artefato/base64 e corrigir o texto sobre gin (Q8).
- [ ] **P1 — Conferir preços item a item** com o proprietário/desenvolvedor, especialmente variantes de pastéis (Q2).
- [ ] **P1 — Criar testes automatizados** para catálogo, preço/gin, mesclagem, total (caso R$ 169,00), mensagem do WhatsApp, busca (incluindo labels de variante/grupo) e persistência local (Q5/Q10/Q13).
- [ ] **P1 — Implementar as decisões do usuário na reimplementação:** persistência local da sacolinha (Q5), indexação de labels de variante/grupo (Q10), meta WCAG 2.1 AA e navegadores recentes com degradação (Q11), validação de dados/ids explícitos (Q13).
- [ ] **P1 — Validar o formato da mensagem com o restaurante** na entrega e versionar o contrato (Q12).
- [ ] **P2 — Confirmar dados oficiais** de endereço/horários/telefone com o restaurante antes de exibi-los (Q9).
- [ ] **P2 — Avaliar data/versão do cardápio** e eventual deep link/histórico de overlay (não decididos; ver `gaps.md`).
- [ ] **P2 — Auditar acessibilidade** (WCAG 2.1 AA como meta) quando houver ambiente de teste; não é bloqueante nesta fase (Q11).
- [ ] **P2 — Limpeza:** `fonte/icon.webp` não é referenciado; `docs/` e `fotos-originais/` são contexto/material de origem.

---

## Histórico de Reclassificações

| De | Para | Afirmação | Evidência |
|---|---|---|---|
| 🔴 | 🟢 | Processo de geração do artefato base64 (externo, IA/Muse) | `questions.md` Q1 |
| 🔴 | 🟢 | Fonte autoritativa do cardápio (transcrição do cardápio físico) | `questions.md` Q2 |
| 🔴 | 🟢 | Fluxo de `pacotes/` (uso único na carga inicial) | `questions.md` Q3 |
| 🟡 | 🟢 | Exposição das pastas de manutenção / publicação restrita | `questions.md` Q4 |
| 🔴 | 🟢 | Persistência da sacolinha (`localStorage`, expiração curta, limpeza após envio) | `questions.md` Q5 |
| 🔴 | 🟢 | Dados de cliente (apenas observação livre; "mesa" condicional) | `questions.md` Q6 |
| 🔴 | 🟢 | Escopo do sistema (cardápio + WhatsApp; sem backend/pagamento/entrega/status/estoque) | `questions.md` Q7 |
| 🔴 | 🟢 | Comportamento do gin em variante sem álcool (desabilitar com dica) | `questions.md` Q8 |
| 🔴 | 🟢 | Horário/telefone/endereço completo (não exibir por enquanto) | `questions.md` Q9 |
| 🔴 | 🟢 | Busca deve indexar labels de variante/grupo (não id) | `questions.md` Q10 |
| 🔴 | 🟢 | Acessibilidade (meta WCAG 2.1 AA; navegadores recentes; degradação) | `questions.md` Q11 |
| 🔴 | 🟢 | Formato da mensagem como contrato vigente, a validar com o restaurante | `questions.md` Q12 |
| 🔴 | 🟢 | Validação em build/teste e ids explícitos de grupos/variantes | `questions.md` Q13 |
| 🔴 | 🟢 | Correções de consistência: cenários de id inexistente, reload da sacolinha e `inert` condicional | código (`index.html`) |
| 🔴 | 🟢 | Reclassificações em artefatos transversais (domínio, arquitetura, C4, ERD, dicionário, ADRs, estado, permissões) | decisões Q1–Q13 + código |

---

## Respostas processadas

- **13 de 13** perguntas respondidas em `questions.md` (status ✅ em 2026-12-17).
- As respostas foram refletidas nas specs das units afetadas (`requirements.md`, `design.md`, `tasks.md`, `contracts.md`) e nos artefatos globais relevantes.
- **Perguntas abertas:** nenhuma das 13; pendências residuais em `gaps.md`.
