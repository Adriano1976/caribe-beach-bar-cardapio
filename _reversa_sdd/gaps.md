# Lacunas e Pendências — caribe-beach-bar-cardapio

> Gerado pelo **Revisor** (Reversa 1.3.7) em 2026-12-17
> As 13 perguntas de `questions.md` foram respondidas. Este arquivo registra o que permaneceu aberto, pendências de implementação (decisões já validadas) e itens fora de escopo/não aplicáveis.

## 1. Lacunas 🔴 remanescentes

| ID | Lacuna | Origem | Spec afetada | Ação sugerida |
|---|---|---|---|---|
| G-01 | Preços aguardam conferência item a item contra o cardápio físico (variantes de pastéis pendentes). | Q2 | `catalogo/tasks.md` T-12 | Conferir com o proprietário/desenvolvedor e corrigir `MENU_DATA`. |
| G-02 | Endereço, horários e telefone fixo oficiais ainda não confirmados pelo restaurante; o site não os exibe. | Q9 | `identidade-contato/requirements.md`, `tasks.md` | Confirmar dados oficiais; só então incluir no rodapé e metadados. |
| G-03 | Sem testes automatizados; apenas o caso de referência manual do README (R$ 169,00). | Revisão | `busca-filtros/tasks.md`; `code-spec-matrix.md`; tasks de todas as units | Criar a suíte de testes prevista nas tasks (incluindo busca com variantes, persistência e mensagem). |
| G-04 | Sem registro de data/versão do cardápio; os dados vivem em `MENU_DATA`. | Revisão | `data-dictionary.md` | Avaliar data/versão do cardápio e processo de atualização (Q2). |
| G-05 | Overlays não alteram URL/histórico; o botão Voltar do navegador não fecha o overlay. | Revisão | `state-machines.md` | Decidir se deep link/histórico de item/overlay entra em escopo futuro. |

## 2. Pendências de implementação (decisões já validadas)

Estas não são lacunas em aberto: são decisões confirmadas pelo usuário (Q1–Q13) que exigem implementação/validação na reimplementação ou na entrega.

- 🟢 **Q1:** criar script de empacotamento reproduzível (`fonte/index.html` + `assets/` → `index.html` raiz com base64/favicon/OG); fonte é origem, raiz é artefato gerado.
- 🟢 **Q3:** documentar o fluxo de `pacotes/` como carga em massa eventual ou removê-lo.
- 🟢 **Q4:** restringir a publicação ao cardápio (ou bloquear `fonte/`, `fotos-originais/`, `docs/`).
- 🟢 **Q5:** persistir a sacolinha em `localStorage` com expiração curta (ex.: mesmo dia), carregar no bootstrap, limpar após o envio e degradar para memória se o storage falhar; reaproveitar pedido anterior fora de escopo.
- 🟢 **Q6/Q7:** manter apenas observação livre; escopo restrito a cardápio + WhatsApp, sem backend/pagamento/entrega/status/estoque/pedido mínimo.
- 🟢 **Q8:** manter gin desabilitado com dica em variante sem álcool; corrigir o README.
- 🟢 **Q10:** indexar labels de variante e de grupo na busca; não indexar id do item.
- 🟢 **Q11:** adotar WCAG 2.1 AA como meta (sem auditoria formal obrigatória nesta fase); navegadores modernos dos últimos 2 anos; degradar sem quebrar o pedido.
- 🟢 **Q12:** validar o formato da mensagem com o restaurante na entrega e versionar mudanças do contrato.
- 🟢 **Q13:** validar dados em build/teste (ids únicos, preço presente/não negativo, variantes completas, foto existente) e ter ids explícitos/estáveis para grupos e variantes.

> Detalhamento por unit em `_reversa_sdd/<unit>/requirements.md`, `design.md` e `tasks.md`.

## 3. Correções na documentação legada (não aplicadas)

- 🟡 **README.md:** descreve imagens em `assets/` para o artefato publicado (que usa base64) e diz que a opção de gin "some" em itens sem álcool (o código desabilita com dica). Correção recomendada, mas **não aplicada** porque `allowLegacyEdits=false` no `.reversa/reversa-config.json`. Ajustar no repositório ou liberar a política de edição.
- 🟢 **`fonte/icon.webp`:** não referenciado por HTML; candidato a remoção/uso.
- 🟢 **`docs/informacoes-coletadas.md` e `fotos-originais/`:** material de pesquisa/origem, não consumido pelo app; permanecem sem unit.
- 🟢 **Nota fixa "R$ 5,00"** na categoria Drinks (BR-46): pode divergir de `CONFIG.ginExtraCents`; centralizar na reimplementação.

## 4. Fora de escopo confirmado

🟢 Login/cadastro, pagamento, entrega, status, estoque, disponibilidade por horário, pedido mínimo, backend, banco de dados, autenticação, reaproveitamento de pedido anterior e painel administrativo não fazem parte do escopo atual. Expansões exigem nova decisão de produto/arquitetura.

## 5. Itens n/a (sem unit correspondente)

- `fotos-originais/` (58 arquivos): material de origem.
- `docs/informacoes-coletadas.md`: contexto de pesquisa (dados não confirmados).
- `fonte/icon.webp`: não referenciado.
- `AGENTS.md`, `.agents/`, `.reversa/`, `.git/`: ferramenta/versionamento, fora do legado.

## 6. Rastreabilidade das respostas

| Pergunta | Status | Onde foi refletida |
|---|---|---|
| Q1 | ✅ Respondida | `empacotamento-publicacao/`, ADR 0005, `architecture.md`, `domain.md`, `soul.md` |
| Q2 | ✅ Respondida | `catalogo/`, ADR 0002, `domain.md`, `data-dictionary.md`, `erd-complete.md` |
| Q3 | ✅ Respondida | `empacotamento-publicacao/`, ADR 0007 |
| Q4 | ✅ Respondida | `empacotamento-publicacao/`, `permissions.md`, `architecture.md` |
| Q5 | ✅ Respondida | `sacolinha/`, `domain.md`, `state-machines.md`, `architecture.md` |
| Q6 | ✅ Respondida | `pedido-whatsapp/` (requirements/contracts/design/tasks), `domain.md` |
| Q7 | ✅ Respondida | `pedido-whatsapp/`, `domain.md`, `architecture.md` |
| Q8 | ✅ Respondida | `detalhe-item/`, `domain.md`, `soul.md` |
| Q9 | ✅ Respondida | `identidade-contato/`, `domain.md` |
| Q10 | ✅ Respondida | `busca-filtros/`, `domain.md`, `soul.md` |
| Q11 | ✅ Respondida | `acessibilidade-navegacao/`, `architecture.md`, `soul.md` |
| Q12 | ✅ Respondida | `pedido-whatsapp/` (contracts/design/tasks) |
| Q13 | ✅ Respondida | `catalogo/`, `data-dictionary.md`, `erd-complete.md`, `architecture.md` |

---

> Nenhuma das 13 perguntas permanece aberta. Pendências residuais (G-01 a G-05) e ações de implementação estão listadas acima.
