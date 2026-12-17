# Fluxograma — Módulo `pedido-whatsapp`

> Gerado pelo **Arqueólogo** (Reversa 1.3.7) em 2026-12-17
> Fonte: `index.html` (em `fonte/index.html`, subtraia 10 das linhas do código).
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Escopo

🟢 Montagem da mensagem de pedido, geração do link `wa.me` com o texto e aplicação dos links fixos de WhatsApp/gin.

## Fluxo principal

```mermaid
flowchart TD
    A["Bootstrap"] --> B["applyWhatsappLinks() (L2674)"]
    B --> C["Todos [data-whatsapp-link] recebem href = CONFIG.whatsappUrl"]
    B --> D["#ginPrice = '+ R$ 5,00'; #ginCheck aria-label"]
    E["Sacolinha alterada / renderCart()"] --> F["refreshCartOrderLink() (L2806)"]
    G["Input em #cartObs"] --> F
    F --> H["WhatsAppMessage.orderUrl(cart, cartObs.value) (L590)"]
    H --> I["WhatsAppMessage.format(cart, generalObservation) (L575)"]
    I --> J["Linhas: 'Nx <orderName> (<variante>, com gin) — R$ subtotal'"]
    J --> K["Obs por linha: '\\nObs: <observation>' (se houver)"]
    K --> L["Cabeçalho 'Olá! Quero pedir pelo cardápio online:'"]
    L --> M["'Total: R$ <total>' + obs geral (se houver)"]
    M --> N["CONFIG.whatsappUrl + '?text=' + encodeURIComponent(message)"]
    N --> O["#cartOrderBtn.href = URL (âncora target=_blank)"]
```

## Formato da mensagem 🟢

```
Olá! Quero pedir pelo cardápio online:
<quantidade>x <orderName> (<variante>, com gin) — R$ <subtotal>
Obs: <observação da linha>
Total: R$ <total>
Obs: <observação geral>
```

- As partes entre parênteses só aparecem se houver extras (`variantLabel` e/ou `com gin`).
- A linha "Obs:" de item só aparece se a linha tiver observação; a observação geral só aparece se não estiver vazia após `Text.cleanObservation`.
- Inclui o total do pedido; não inclui nome do cliente, endereço, forma de pagamento, taxa de entrega ou dados de mesa.

## Regras e pontos de atenção

| Regra | Local | Confiança |
|---|---|---|
| O número do WhatsApp fica em `CONFIG.whatsappUrl = "https://wa.me/+5579998497510"`. | L406–L410 | 🟢 |
| O link do pedido é montado no cliente: URL base + `?text=` + `encodeURIComponent(mensagem)`. | L590–L593 | 🟢 |
| A mensagem lista as linhas da sacolinha na ordem em que foram criadas. | L576–L585 | 🟢 |
| O rótulo do extra "com gin" é escrito em minúsculas na mensagem; a variante usa o `label` original. | L537–L542 | 🟢 |
| A observação por linha foi limpa no momento de adicionar; a observação geral é limpa apenas na hora de formatar. | L2849, L586–L587, L622 | 🟢 |
| Os links fixos (hero e rodapé) recebem apenas a URL do WhatsApp, **sem** `text`; o pedido montado só vai no botão da sacolinha. | L264, L296, L2674–L2677, L2806–L2809 | 🟢 |
| `applyWhatsappLinks` roda uma vez no bootstrap; alterações de `CONFIG` em tempo de execução não atualizam os links fixos até recarregar. | L2674–L2681, L2940 | 🟢 |
| O preço exibido do gin é formatado a partir de `CONFIG.ginExtraCents` no bootstrap. | L2678–L2680 | 🟢 |
| O botão "Pedir no WhatsApp" da sacolinha é uma âncora com `target="_blank"` e `rel="noopener"`; não há handler JavaScript de clique, apenas atualização do `href`. | L382, L2809 | 🟢 |
| A mensagem pode ficar longa, mas não há limite codificado no JS para o tamanho total; os campos de observação têm `maxlength="200"` no HTML. | L347, L376 | 🟢 |
| O `encodeURIComponent` codifica quebras de linha, acentos e símbolos (ex.: `R$`, `—`). | L592 | 🟢 |
| Não há integração de API do WhatsApp, apenas deep link; o envio depende do app/site do WhatsApp. | L590–L593 | 🟢 |
| Teste de referência do README: Moqueca de Peixe (14000) + jarra de acerola (1500) + 2 Sprite (2 × 700) = **16900** centavos → `R$ 169,00`. | README.md; dados | 🟢 |

## Funções e métodos

| Função/método | Local | Parâmetros | Retorno |
|---|---|---|---|
| `WhatsAppMessage.format(cart, generalObservation)` | L575 | `cart: Cart`, `generalObservation: string` | `string` da mensagem |
| `WhatsAppMessage.orderUrl(cart, generalObservation)` | L590 | `cart: Cart`, `generalObservation: string` | URL `wa.me` com `text` |
| `applyWhatsappLinks()` | L2674 | — | — |
| `refreshCartOrderLink()` | L2806 | — | — |
| `Text.cleanObservation(s)` | L622 | `s: string` | `string` sem espaços repetidos nas pontas |
