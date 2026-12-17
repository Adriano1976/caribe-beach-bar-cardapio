# Pedido via WhatsApp, Design Técnico

> Unit `pedido-whatsapp` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `code-analysis.md`, `domain.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Interface

| Símbolo | Assinatura | Retorno | Observação | Confiança |
|---|---|---|---|---|
| `WhatsAppMessage.format` | `(cart: Cart, generalObservation: string)` | `string` | Mensagem completa | 🟢 L575 |
| `WhatsAppMessage.orderUrl` | `(cart: Cart, generalObservation: string)` | `string` | `CONFIG.whatsappUrl + "?text=" + encodeURIComponent(...)` | 🟢 L590 |
| `applyWhatsappLinks` | `()` | `void` | Aplica `CONFIG.whatsappUrl` aos `[data-whatsapp-link]`; atualiza gin | 🟢 L2674 |
| `refreshCartOrderLink` | `()` | `void` | Atualiza totais e `href` do botão da sacolinha | 🟢 L2806 |
| `Text.cleanObservation` | `(s: string)` | `string` | Colapsa espaços e faz `trim` | 🟢 L622 |
| `CONFIG.whatsappUrl` | constante | `string` | `https://wa.me/+5579998497510` | 🟢 L407 |

### Formato da mensagem (contrato)

```text
Olá! Quero pedir pelo cardápio online:
<quantidade>x <orderName> (<variantLabel>, com gin) — R$ <subtotal>
Obs: <observação da linha>
Total: R$ <total>
Obs: <observação geral>
```

🟢 Parênteses de extras aparecem apenas se houver variante/gin; "Obs:" de linha só se houver observação; "Obs:" geral só se `cleanObservation` não for vazio.

## Fluxo Principal

1. 🟢 O bootstrap chama `applyWhatsappLinks()` (L2940), que percorre `[data-whatsapp-link]` (hero L264 e rodapé L296), define `href = CONFIG.whatsappUrl`, e atualiza `#ginPrice` e `aria-label` de `#ginCheck` com `Money.format(CONFIG.ginExtraCents)` (L2674–L2681).
2. 🟢 A cada mudança da sacolinha ou abertura do diálogo, `renderCart` (L2811–L2818) ou `addSelectionToCart`/ações chamam `refreshCartOrderLink` (via `renderCart`).
3. 🟢 `refreshCartOrderLink` atualiza `#cartTotal` e `#cartOrderTotal` com `Money.format(cart.totalCents)` e define `#cartOrderBtn.href = WhatsAppMessage.orderUrl(cart, #cartObs.value)` (L2806–L2810).
4. 🟢 `orderUrl` chama `format(cart, generalObservation)`: para cada linha monta `quantity + "x " + name`, extras entre parênteses (`variantLabel`, `com gin`), `" — "` + `Money.format(subtotalCents)` e, se houver, `"\nObs: " + observation` (L575–L584).
5. 🟢 Junta as linhas com `"\n"`, prefixa o cabeçalho, acrescenta `"\nTotal: " + Money.format(cart.totalCents)` e, se a observação geral limpa não for vazia, `"\nObs: " + general` (L584–L588).
6. 🟢 Codifica com `encodeURIComponent` e concatena a `CONFIG.whatsappUrl` (L591–L593).
7. 🟢 O usuário clica no botão (âncora `target="_blank" rel="noopener"`), que abre o WhatsApp com o texto; o app não recebe retorno (L382–L385).

## Fluxos Alternativos

- 🟢 **Linha sem extras:** não há parênteses; só `Nx <name> — R$ subtotal`.
- 🟢 **Linha sem observação:** não há linha `Obs:`.
- 🟢 **Sacolinha sem observação geral:** não há `Obs:` final.
- 🟢 **Sacolinha vazia:** a barra de pedido fica oculta (`#cartOrderbar.hidden = true`); se `orderUrl` fosse chamado, o texto teria cabeçalho + "Total: R$ 0,00" (não é caminho da UI).
- 🟢 **Observação geral digitada:** `input` em `#cartObs` chama apenas `refreshCartOrderLink`, sem re-renderizar linhas (L2914).
- 🟢 **Links fixos:** hero e rodapé abrem a conversa sem `text`; não passam pelo formatador (L2674–L2677).
- 🟢 **Gin:** o valor exibido deriva de `CONFIG.ginExtraCents` no bootstrap; a nota da categoria Drinks tem texto fixo separado.
- 🟢 **`CONFIG` congelado:** não pode ser alterado em runtime; `applyWhatsappLinks` roda uma única vez.
- 🟡 **Falha do deep link:** se o dispositivo não tiver WhatsApp/app/site compatível, não há fallback no código.

## Dependências

- 🟢 `sacolinha`: `Cart` (linhas, total), `cartObs`, botão/total do pedido; `renderCart` chama `refreshCartOrderLink`.
- 🟢 `identidade-contato`: `CONFIG.whatsappUrl`, links fixos do hero/rodapé, texto/ARIA do gin.
- 🟢 `Money.format` e `Text.cleanObservation`.
- 🟢 DOM: `#cartTotal`, `#cartOrderTotal`, `#cartOrderBtn`, `#cartObs`, `#ginPrice`, `#ginCheck`, `[data-whatsapp-link]`.
- 🟢 Navegador: `encodeURIComponent`; app/site WhatsApp.
- 🟡 Nenhuma biblioteca/API externa.

## Decisões de Design Identificadas

| Decisão | Evidência no código | Confiança |
|---|---|---|
| Pedido fechado via deep link `wa.me` com mensagem no parâmetro `text` | L407, L590–L593 | 🟢 |
| Formato de mensagem em texto puro, determinístico, com cabeçalho e total | L575–L588 | 🟢 |
| Número/URL centralizados em `CONFIG` | L406–L410, L2674–L2677 | 🟢 |
| Links fixos não carregam o pedido (apenas o botão da sacolinha) | L264, L296, L382, L2806–L2809 | 🟢 |
| Atualização do link via DOM (âncora), sem handler de clique | L2806–L2809, L382 | 🟢 |
| `?text=` codificado com `encodeURIComponent` | L591–L593 | 🟢 |
| Sem backend, status ou confirmação | L574–L594; ausência de `fetch` | 🟢 |
| Bandeira de gin refletida em texto/ARIA no bootstrap | L2678–L2680 | 🟢 |

## Estado Interno

- 🟢 Não há estado próprio persistente; a unidade lê `cart` (unit `sacolinha`) e `#cartObs.value` (DOM) a cada atualização.
- 🟢 O único estado escrito é o `href` de `#cartOrderBtn`, os textos de total e o texto/ARIA do gin.
- 🟡 `#cartObs.value` não é limpo ao fechar/abrir a sacolinha, só ao "Limpar pedido" (ou recarregar).

## Observabilidade

- 🟢 Nenhum log/métrica/trace; não há registro de quantos pedidos foram gerados ou abertos.
- 🟢 Não há tratamento de sucesso/falha do envio (o app não sabe se o WhatsApp foi aberto/enviado).

## Riscos e Lacunas

- 🟢 **Q6:** só observação livre; sem campos estruturados na entrega atual; campo opcional "mesa" condicionado ao QR por mesa; endereço apenas com delivery.
- 🟢 **Q7:** escopo restrito a cardápio + WhatsApp; sem pagamento/entrega/status/estoque/backend. 🟢 **Q12:** formato tratado como contrato vigente; validar com o restaurante na entrega e versionar mudanças.
- 🟡 Deep link depende do dispositivo; sem fallback/tratamento de erro.
- 🟡 Sem limite de tamanho total da mensagem no JS; apenas observações têm `maxlength="200"`.
- 🟡 Sem testes automatizados do formato; o README só descreve um caso manual (R$ 169,00).
- 🟢 Nota fixa de gin "R$ 5,00" na categoria Drinks (BR-46) pode divergir de `CONFIG.ginExtraCents`.
- 🟢 `applyWhatsappLinks` só roda no bootstrap; se `CONFIG` mudasse em runtime (não é possível por congelamento), os links não seriam reaplicados.
- 🟡 O contrato da mensagem precisa ser validado com o atendimento do restaurante (formato/legibilidade).
