# Pedido via WhatsApp, Contratos Externos

> Unit `pedido-whatsapp` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` L406–L410, L574–L594, L2674–L2681, L2806–L2810, L382–L385; `README.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## 1. Natureza do contrato

🟢 Este contrato **não é HTTP/REST/RPC**. É uma integração de saída por **deep link do WhatsApp**: o aplicativo/navegador abre a URL `https://wa.me/<numero>?text=<mensagem codificada>`. O app não recebe resposta, confirmação, status ou callback.

| Atributo | Valor | Confiança |
|---|---|---|
| Direção | Saída (aplicação → navegador → WhatsApp) | 🟢 |
| Protocolo | HTTPS/URL scheme `wa.me` com query `text` | 🟢 |
| Base | `CONFIG.whatsappUrl = "https://wa.me/+5579998497510"` | 🟢 |
| Autenticação | Nenhuma | 🟢 |
| Formato do payload | Texto simples codificado com `encodeURIComponent` | 🟢 |
| Resposta/ack | Nenhuma no app | 🟢 |
| Retry/circuit breaker | Nenhum | 🟢 |

## 2. Contrato do deep link

| Método/verbo | "Caminho" | Entrada | Saída | Status/erro |
|---|---|---|---|---|
| Abertura de URL | `https://wa.me/+5579998497510?text=<texto-percent-encoded>` | Mensagem do pedido (string) | Abre a conversa do WhatsApp com o texto | Sem status HTTP no app; falha silenciosa se o ambiente não abrir o WhatsApp 🟡 |

🟢 O `href` é montado por `WhatsAppMessage.orderUrl(cart, generalObservation)` e aplicado a `#cartOrderBtn.href` por `refreshCartOrderLink()` (L590–L593, L2806–L2810). A âncora tem `target="_blank"` e `rel="noopener"` (L382).

🟢 **Parâmetros permitidos:** somente `text`. O número faz parte do caminho/base em `CONFIG.whatsappUrl`.

🟢 **Codificação:** `encodeURIComponent(mensagem)`; quebras de linha viram `%0A`, espaços `%20`, acentos/símbolos escapados. Exemplo de prefixo: `https://wa.me/+5579998497510?text=Ol%C3%A1!%20Quero%20pedir...` (o restante depende da mensagem).

🟢 **Links fixos:** os botões do hero e do rodapé usam `CONFIG.whatsappUrl` **sem** `?text=`, portanto abrem a conversa sem mensagem pronta (L264, L296, L2674–L2677).

## 3. Contrato da mensagem

### 3.1 Gramática

```text
Mensagem      := Cabecalho "\n" Linha+ "\nTotal: " Moeda [ "\nObs: " ObservacaoGeral ]
Cabecalho     := "Olá! Quero pedir pelo cardápio online:"
Linha         := Quantidade "x " NomeDoPedido [ " (" Extras ")" ] " — " Moeda [ "\nObs: " ObservacaoLinha ]
Extras        := Variante [ ", com gin" ] | "com gin"
Quantidade    := inteiro 1..99
NomeDoPedido  := orderPrefix + item.name
Moeda         := "R$ " milhar "." milhar "," centavos
```

🟢 Regras de renderização:
- `Linha` vazia não existe; cada item da sacolinha gera uma linha.
- Separador de linha: `\n` (quebra de linha). O texto não termina com `\n`.
- `Moeda` usa `Money.format` (ponto no milhar, vírgula decimal, 2 casas).
- `Variante` usa o `label` original; o adicional de gin é escrito literalmente `com gin` (minúsculas).
- `ObservacaoLinha` foi limpa por `Text.cleanObservation` no momento de adicionar.
- `ObservacaoGeral` é limpa por `Text.cleanObservation` ao formatar; só aparece se não vazia.
- `Total` é `cart.totalCents` formatado.
- A ordem das linhas é a ordem de criação da sacolinha.

### 3.2 Exemplo confirmado (caso de referência do README)

```text
Olá! Quero pedir pelo cardápio online:
1x Moqueca de Peixe — R$ 140,00
1x Suco de Acerola (Jarra) — R$ 15,00
2x Sprite Lata — R$ 14,00
Total: R$ 169,00
```

🟢 Fonte: `README.md` (teste de referência) + dados (Moqueca 14000; Acerola Jarra 1500; Sprite Lata 700) + formato de `WhatsAppMessage.format`.

### 3.3 Exemplo com extras e observações

```text
Olá! Quero pedir pelo cardápio online:
1x Moqueca de Peixe — R$ 140,00
Obs: sem cebola
2x Caipirinha de Limão (Vodka, com gin) — R$ 60,00
Total: R$ 200,00
Obs: mesa 12
```

🟢 Derivação: Caipirinha variant Vodka 2500 + gin 500 = 3000; ×2 = 6000; total 14000+6000=20000.

## 4. Contrato de atualização do link

🟢 Pré-condição: qualquer alteração de carrinho (adicionar, alterar quantidade, remover, limpar) ou digitação em `#cartObs`.
🟢 Ação: `refreshCartOrderLink()` recalcula totais e `href` do botão; `openCart()`/`renderCart()` também chamam a atualização.
🟢 Efeito: o botão sempre reflete o estado corrente do carrinho e a observação geral; o usuário decide quando clicar.
🟢 Sem efeitos colaterais de rede; nenhum envio automático.

## 5. Erros e limites

| Situação | Comportamento observado | Confiança |
|---|---|---|
| WhatsApp indisponível no dispositivo | O navegador tenta abrir; o app não trata a falha | 🟡 |
| Navegador bloqueia nova aba/popup | A âncora tenta abrir; sem fallback no app | 🟡 |
| Mensagem muito longa | Sem limite total no JS; campos de observação têm `maxlength="200"` | 🟢 |
| Sacolinha vazia | A barra de pedido fica oculta; o botão não é oferecido | 🟢 |
| Número/URL inválidos | Não há validação; `CONFIG` é constante e congelada | 🟢 |
| Caracteres especiais na observação | São codificados por `encodeURIComponent` | 🟢 |

## 6. Segurança e privacidade

- 🟢 O contrato não transporta credenciais, tokens ou dados de pagamento.
- 🟢 O único conteúdo é o texto do pedido; dados pessoais só entram se o usuário os digitar na observação.
- 🟢 O app não armazena o pedido nem a mensagem; a URL é local ao navegador.
- 🟡 O número de telefone e a URL aparecem no HTML público.
- 🟢 Não há assinatura/integridade do texto; a confiança é do canal WhatsApp e do atendimento.

## 7. Versionamento e compatibilidade

- 🟢 Mudança de contrato: alteração no cabeçalho, separador, rótulos ou ordem quebra a leitura pelo atendimento e deve ser tratada como mudança de contrato (documentar/versionar).
- 🟢 Implementação atual: `WhatsAppMessage.format`/`orderUrl`; não há versão explícita no payload.
- 🟡 O comportamento do `wa.me` (app/site) é externo e pode variar por dispositivo/região.
- 🟢 **Q12 (2026-12-17):** o formato não foi validado formalmente pelo atendimento; tratá-lo como contrato vigente, testado pelo desenvolvedor, validar com o restaurante na entrega e versionar mudanças.
- 🟢 **Q6 (2026-12-17):** manter apenas observação livre; o campo opcional "mesa" só entra se o pedido for por mesa via QR; endereço apenas com delivery.

## 8. Test vectors

| Entrada | Saída esperada |
|---|---|
| 1x Moqueca de Peixe (14000) + 1x Suco de Acerola Jarra (1500) + 2x Sprite Lata (2×700) | Mensagem do item 3.2; total R$ 169,00; URL decodificada igual ao texto |
| 2x Caipirinha de Limão (Vodka+gin, 2×3000) + obs geral "mesa 12" | Mensagem do item 3.3; total R$ 60,00 + obs no fim |
| Linha sem variante/gin/obs | Sem parênteses e sem linha "Obs:" |
| Observação "  sem   cebola  " | "Obs: sem cebola" |
