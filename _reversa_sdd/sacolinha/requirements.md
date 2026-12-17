# Sacolinha

> Unit `sacolinha` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `domain.md`, `sacolinha.md`, `state-machines.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Visão Geral

🟢 A sacolinha é o carrinho de pedido em memória do cliente. Permite adicionar itens com variante/gin/observação/quantidade, mesclar linhas iguais, alterar quantidades, remover linhas, limpar o pedido, conferir total e contagem e visualizar tudo em um diálogo tela cheia. O estado vive apenas na sessão do navegador e é consumido pela mensagem de WhatsApp.

## Responsabilidades

- 🟢 Manter linhas do pedido com quantidades, subtotais e metadados (item, variante, gin, observação, foto).
- 🟢 Mesclar linhas de mesma chave e aplicar limites de quantidade.
- 🟢 Calcular contagem (soma das quantidades), total e estado vazio.
- 🟢 Renderizar o diálogo da sacolinha, linhas, resumo, observação geral e FAB.
- 🟢 Gerenciar ações (plus/minus/remove/limpar), feedback (toast) e foco.
- 🟢 Atualizar o link do pedido/WhatsApp (em conjunto com `pedido-whatsapp`).

## Regras de Negócio

- 🟢 **BR-22:** linhas da sacolinha são mescladas quando compartilham a chave `itemId|variantLabel|withGin|observation`; quantidades são somadas (máx. 99). Chaves diferentes geram linhas separadas.
- 🟢 **BR-23:** `+`/`−` alteram a quantidade entre 1 e 99; ao chegar a ≤ 0 a linha é removida; "Remover" exclui a linha.
- 🟢 **BR-24:** total = soma dos subtotais (`unitCents × quantity`); a contagem exibida no FAB soma as quantidades (não o número de linhas).
- 🟢 **BR-25:** a sacolinha é apenas em memória; recarregar a página esvazia o pedido; não há storage, cookies ou backend.
- 🟢 **BR-26:** "Limpar pedido" esvazia as linhas e a observação geral; o contador interno `nextLineId` não é reiniciado.
- 🟢 **BR-27:** o FAB fica oculto com a sacolinha vazia e exibe contagem + total quando há itens.
- 🟢 **BR-28:** a linha guarda um snapshot de nome/preço unitário/foto/variante do momento da inclusão; não recalcula se o catálogo mudar.
- 🟢 A quantidade máxima por linha é `CONFIG.maxQuantity = 99`.
- 🟢 A observação geral fica no `<textarea id="cartObs">` (máx. 200 caracteres) e não pertence ao modelo de linhas.
- 🟢 O id de linha (`nextLineId`) começa em 1 e só incrementa ao criar linha nova (mesclagem não incrementa).
- 🟢 **Q5 (2026-12-17):** na reimplementação, persistir a sacolinha em `localStorage` com expiração curta (ex.: mesmo dia) e limpar após o envio do pedido; sem backend. Reaproveitar pedido anterior ("pedir de novo") fica fora de escopo.

## Requisitos Funcionais

| ID | Requisito | Prioridade | Confiança | Critério de Aceite |
|---|---|---|---|---|
| RF-01 | Adicionar à sacolinha um item com variante, gin, observação e quantidade, criando uma linha. | Must | 🟢 | Após adicionar "Moqueca de Peixe" 2x, há uma linha com quantidade 2 e subtotal R$ 280,00. |
| RF-02 | Mesclar linhas com a mesma chave (item + variante + gin + observação), somando quantidades até 99. | Must | 🟢 | Adicionar a mesma seleção duas vezes resulta em uma linha com quantidade somada. |
| RF-03 | Criar linha separada quando variante, gin ou observação diferirem. | Must | 🟢 | Mesmo item com "sem cebola" e "com cebola" gera duas linhas. |
| RF-04 | Permitir aumentar/diminuir quantidade; remover a linha ao chegar a 0; limitar em 99. | Must | 🟢 | “−” em 1 remove a linha; “+” em 99 não passa de 99. |
| RF-05 | Permitir remover uma linha explicitamente. | Must | 🟢 | Botão "Remover" exclui a linha e atualiza total/FAB. |
| RF-06 | Limpar todo o pedido (linhas + observação geral) e re-renderizar. | Should | 🟢 | Após "Limpar pedido", a sacolinha fica vazia e o FAB some. |
| RF-07 | Calcular e exibir total e contagem em sacolinha e FAB. | Must | 🟢 | 1 Moqueca (14000) + 1 jarra de acerola (1500) + 2 Sprite (2×700) → total 16900; FAB "Ver pedido · 4 itens · R$ 169,00". |
| RF-08 | Exibir diálogo da sacolinha com linhas (thumb/fallback, nome, extras, preço "cada", observação, controles, subtotal), resumo e observação geral. | Must | 🟢 | Linhas renderizadas com os dados corretos; fallback com a inicial do nome quando não há foto. |
| RF-09 | Exibir estado vazio com mensagem orientando voltar ao cardápio. | Should | 🟢 | Com zero linhas, `#cartEmpty` visível e resumo/barra/limpar ocultos. |
| RF-10 | Atualizar o link/total do botão de pedido sempre que a sacolinha ou a observação geral mudar. | Must | 🟢 | Alterar a quantidade ou digitar observação atualiza o `href` do botão e os totais exibidos. |
| RF-11 | Exibir o FAB somente quando a sacolinha tiver itens; seu rótulo usa singular/plural. | Should | 🟢 | 1 item → "1 item"; 2 itens → "2 itens"; total formatado. |
| RF-12 | Após ações de linha, tentar manter o foco no mesmo botão de ação; fallback para "−" ou Voltar. | Should | 🟢 | Remover a última linha foca o botão Voltar; "Limpar" foca Voltar. |
| RF-13 | Persistir a sacolinha em `localStorage` com expiração curta (ex.: mesmo dia), sem backend, e limpar após o envio do pedido; reaproveitar pedido anterior fica fora de escopo. | Must | 🟢 (Q5) | Recarregar dentro do prazo preserva o pedido; expirado ou após envio, fica vazio; sem localStorage, degradar para memória. |
| RF-14 | Preservar snapshots de nome/preço/variante/foto na linha. | Should | 🟢 | Alteração futura do catálogo não altera linhas existentes na mesma sessão. |

| RF-15 | Descartar dados persistidos expirados no carregamento e limpar a persistência após o acionamento do pedido (gatilho: clique em "Pedir no WhatsApp"; não há confirmação do WhatsApp). | Must | 🟢 (Q5; gatilho de limpeza 🟡) | Dados expirados não reaparecem; após acionar o pedido, a sacolinha persistida é limpa. |

## Requisitos Não Funcionais

| Tipo | Requisito inferido | Evidência no código | Confiança |
|---|---|---|---|
| Acessibilidade | Diálogo modal com `role="dialog"`, `aria-modal`, foco preso, Esc, rótulos ARIA em botões de quantidade/remover, `aria-live` no total. | `index.html` L361–L388, L2619–L2651, L2724–L2741, L2920–L2937 | 🟢 |
| Desempenho | Operações em memória (arrays) sem rede; re-renderização do HTML das linhas a cada ação. | L521–L571, L2811–L2818 | 🟢 |
| Segurança | Conteúdo de linha (nome, variante, observação) escapado na view; URL do pedido via `encodeURIComponent` na unit de WhatsApp. | L2535–L2538, L2620–L2644 | 🟢 |
| Portabilidade | Nenhuma persistência/cookie; o carrinho funciona apenas na sessão. | L546–L571; ausência de storage | 🟢 |
| Compatibilidade | `hidden` e `aria-live` para estados; sem dependência de biblioteca. | L371–L385, L390 | 🟢 |

## Critérios de Aceitação

```gherkin
🟢 Cenário: adicionar e mesclar
Dado a sacolinha vazia
Quando o cliente adiciona "Moqueca de Peixe" (1x) e depois o mesmo item (1x)
Então existe uma única linha com quantidade 2 e subtotal R$ 280,00

🟢 Cenário: observação diferente gera linha separada
Dado o item "Moqueca de Peixe" adicionado com observação "sem cebola"
Quando o cliente adiciona o mesmo item com observação "com cebola"
Então existem duas linhas distintas

🟢 Cenário: limite de quantidade
Dado uma linha com quantidade 99
Quando o cliente tenta aumentar
Então a quantidade permanece 99 e o botão "+" fica desabilitado

🟢 Cenário: diminuir até remover
Dado uma linha com quantidade 1
Quando o cliente clica em "−"
Então a linha é removida e o total é recalculado

🟢 Cenário: total e contagem
Dado 1 Moqueca (R$ 140,00), 1 jarra de suco de acerola (R$ 15,00) e 2 Sprite Lata (R$ 14,00)
Quando a sacolinha é exibida
Então o total é R$ 169,00 e o FAB mostra 4 itens

🟢 Cenário: limpar pedido
Dado uma sacolinha com itens e observação geral
Quando o cliente clica em "Limpar pedido"
Então as linhas e a observação são apagadas, e o FAB fica oculto

🟢 Cenário: estado vazio
Dado a sacolinha sem linhas
Quando o diálogo é aberto
Então a mensagem de sacolinha vazia é exibida e resumo/barra/limpar ficam ocultos

🟢 Cenário: observação geral
Dado uma sacolinha com itens
Quando o cliente digita uma observação geral
Então o link do botão de pedido é atualizado com a observação sem re-renderizar as linhas

🟢 Cenário: recarregar a página (Q5)
Dado uma sacolinha com itens adicionada dentro do prazo de expiração
Quando o cliente recarrega a página
Então o pedido é preservado a partir do localStorage
E após a expiração (ex.: mesmo dia) os dados são descartados

🟢 Cenário: limpeza após o pedido (Q5)
Dado uma sacolinha persistida com itens
Quando o cliente aciona "Pedir no WhatsApp"
Então a sacolinha e a persistência são limpas (sem confirmação de envio pelo WhatsApp)
```

## Prioridade (MoSCoW)

| Requisito | MoSCoW | Justificativa |
|---|---|---|
| Adicionar/mesclar linhas | Must | Caminho crítico do pedido |
| Alterar/remover quantidade | Must | Controle do pedido |
| Total e contagem | Must | Informação essencial |
| Renderizar linhas e estado vazio | Must | Entrega visual do pedido |
| Limpar pedido | Should | Conveniência |
| FAB | Should | Acesso ao pedido |
| Observação geral | Should | Personalização |
| Snapshots de linha | Should | Consistência na sessão |
| Persistência local da sacolinha (Q5) | Must | Decisão confirmada; expiração curta; limpeza após envio |

## Rastreabilidade de Código

| Arquivo | Função / Classe | Cobertura |
|---|---|---|
| `index.html` | `CartLine`, `Cart` (L521–L571) | 🟢 |
| `index.html` | `CartView` (L2619–L2651) | 🟢 |
| `index.html` | `refreshCartFab`, `refreshCartOrderLink`, `renderCart`, `openCart`, `closeCart`, `handleCartAction`, `showToast` (L2799–L2868) | 🟢 |
| `index.html` | Listeners de FAB/sacolinha/limpar/observação (L2905–L2918) | 🟢 |
| `index.html` | HTML do FAB e do diálogo `#cart` (L304–L307, L361–L388) | 🟢 |

## Lacunas Relacionadas

- 🟢 **Q5:** persistência local em `localStorage` com expiração curta e limpeza após o envio; reaproveitamento fora de escopo. 🟡 Detalhe de chave/formato/gatilho de limpeza a definir na implementação.
- 🟢 Chave com `|` pode colidir teoricamente se dados contiverem o separador (labels atuais não contêm).
- 🟢 `nextLineId` não reinicia com `clear()` (inofensivo para a UI).
- 🟡 Sem testes automatizados; sem auditoria de acessibilidade do diálogo.
- 🟢 Snapshot de linha pode ocultar mudanças de catálogo na mesma sessão.
