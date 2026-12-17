# Pedido via WhatsApp

> Unit `pedido-whatsapp` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `domain.md`, `pedido-whatsapp.md`, `README.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Visão Geral

🟢 Transforma a sacolinha em uma **única mensagem de texto** com itens, extras (variante/gin), observações, total e observação geral, e monta um **deep link do WhatsApp** (`wa.me?text=...`) para o cliente enviar ao restaurante. Também aplica o número configurado aos botões fixos de WhatsApp/gin. Não há backend, API do WhatsApp, status ou confirmação de pedido.

## Responsabilidades

- 🟢 Formatar a mensagem do pedido a partir do carrinho e da observação geral.
- 🟢 Montar e codificar a URL `wa.me` com o texto.
- 🟢 Atualizar o `href` do botão de pedido sempre que o carrinho ou a observação geral mudar.
- 🟢 Aplicar `CONFIG.whatsappUrl` aos links fixos (hero/rodapé) e atualizar texto/ARIA do acréscimo de gin.
- 🟢 Garantir que só o botão da sacolinha leve o pedido; links fixos abrem a conversa sem texto.

## Regras de Negócio

- 🟢 **BR-29:** a mensagem contém cabeçalho, linhas com quantidade/nome/extras/subtotal, observação por linha (se houver), total e observação geral (se houver).
- 🟢 **BR-30:** a mensagem não inclui nome do cliente, endereço, pagamento, entrega ou taxa.
- 🟢 **BR-31:** o número/URL fica em `CONFIG.whatsappUrl = "https://wa.me/+5579998497510"`; a URL é `CONFIG.whatsappUrl + "?text=" + encodeURIComponent(mensagem)`.
- 🟢 **BR-32:** botões fixos de WhatsApp (hero/rodapé) têm apenas a URL base, sem `text`; só o botão da sacolinha leva o pedido montado.
- 🟢 **BR-33:** não há backend/API/status/validação de disponibilidade; o sistema termina ao abrir o WhatsApp.
- 🟢 **BR-34:** não há pedido mínimo, estoque, disponibilidade por horário, taxa de serviço, pagamento ou entrega no sistema.
- 🟢 **BR-35:** `CONFIG` é congelado (`Object.freeze`).
- 🟢 O rótulo de extra "com gin" é escrito em minúsculas; a variante usa o `label` original.
- 🟢 As linhas aparecem na ordem em que foram adicionadas à sacolinha.
- 🟢 Observações (linha e geral) são limpas (trim/espaços colapsados) antes de entrar na mensagem.
- 🟢 As mensagens de texto dos campos de observação são limitadas pela interface a 200 caracteres; não há limite de tamanho total no JS.
- 🟢 O acréscimo de gin na mensagem reflete `CONFIG.ginExtraCents`; porém a nota da categoria Drinks tem o texto fixo "R$ 5,00" (BR-46).
- 🟢 O teste de referência do README: Moqueca de Peixe (R$ 140,00) + jarra de suco de acerola (R$ 15,00) + 2 Sprite Lata (R$ 14,00) = **R$ 169,00**.

- 🟢 **Q6 (2026-12-17):** manter apenas a observação livre; sem campo estruturado de nome/mesa/endereço na entrega atual; se o pedido passar a ser feito por mesa via QR, adicionar campo opcional "mesa" na sacolinha e na mensagem; endereço só se houver delivery.
- 🟢 **Q7 (2026-12-17):** escopo restrito a consultar cardápio e enviar mensagem pelo WhatsApp; sem pagamento, entrega, status, estoque, disponibilidade por horário, pedido mínimo, backend, banco ou autenticação; custo de operação zero e sem comissão. Expansões exigem nova decisão de produto/arquitetura.
- 🟢 **Q12 (2026-12-17):** o formato atual não foi validado formalmente pelo atendimento; é o contrato vigente, testado pelo desenvolvedor; validar com o restaurante na entrega e versionar qualquer mudança.

## Requisitos Funcionais

| ID | Requisito | Prioridade | Confiança | Critério de Aceite |
|---|---|---|---|---|
| RF-01 | Formatar a mensagem com o cabeçalho fixo "Olá! Quero pedir pelo cardápio online:" seguido pelas linhas do pedido e pelo total. | Must | 🟢 | O texto começa com o cabeçalho e termina com "Total: R$ 169,00" no caso de referência. |
| RF-02 | Em cada linha, incluir `Nx <orderName>` e, se houver extras, `(<variante>, com gin)` antes do travessão com o subtotal. | Must | 🟢 | "2x Caipirinha de Limão (Vodka, com gin) — R$ 60,00". |
| RF-03 | Incluir observação da linha em nova linha "Obs: ..." apenas quando existir. | Should | 🟢 | Linha com "sem cebola" exibe "Obs: sem cebola". |
| RF-04 | Incluir a observação geral em nova linha "Obs: ..." após o total, apenas se não vazia. | Should | 🟢 | Observação "mesa 12" aparece no fim da mensagem. |
| RF-05 | Montar o link do pedido com `CONFIG.whatsappUrl + "?text=" + encodeURIComponent(mensagem)`. | Must | 🟢 | A mensagem é decodificável do parâmetro `text` e equivale ao texto formatado. |
| RF-06 | Atualizar o `href` do botão da sacolinha e os totais exibidos a cada mudança do carrinho. | Must | 🟢 | Alterar quantidade/subtrair/limpar atualiza o link e os totais. |
| RF-07 | Atualizar o link quando a observação geral mudar, sem re-renderizar as linhas. | Should | 🟢 | Digitar em `#cartObs` altera o `href` e mantém as linhas. |
| RF-08 | Aplicar `CONFIG.whatsappUrl` aos links fixos `[data-whatsapp-link]` (hero e rodapé). | Must | 🟢 | Os dois links apontam para o WhatsApp configurado, sem `text`. |
| RF-09 | Derivar o texto/ARIA do acréscimo de gin de `CONFIG.ginExtraCents`. | Should | 🟢 | `ginExtraCents=500` exibe "+ R$ 5,00" e aria-label correspondente. |
| RF-10 | Abrir o link do pedido em nova aba segura (`target="_blank"`, `rel="noopener"`). | Should | 🟢 | O botão da sacolinha possui esses atributos e não tem handler de clique. |
| RF-11 | Não enviar nem armazenar o pedido no sistema; depender exclusivamente do WhatsApp. | Must | 🟢 | Não existe chamada de rede/API para o envio; o pedido só existe no texto e na URL. |
| RF-12 | Exibir os totais formatados (pedido e sacolinha) usando o formatador de moeda. | Must | 🟢 | Totais e subtotais aparecem como `R$ x.xxx,xx`. |

| RF-13 | Manter apenas observação livre, sem campos estruturados de cliente na entrega atual; evolução condicional: campo opcional "mesa" se o pedido for por mesa via QR; endereço apenas com delivery. | Must | 🟢 (Q6) | A mensagem não inclui nome/mesa/endereço; a observação livre é preservada. |
| RF-14 | Validar o formato da mensagem com o restaurante na entrega e versionar mudanças do contrato. | Should | 🟢 (Q12) | Validação registrada com o restaurante; mudanças versionadas em `contracts.md`. |

## Requisitos Não Funcionais

| Tipo | Requisito inferido | Evidência no código | Confiança |
|---|---|---|---|
| Segurança | Uso de `encodeURIComponent` para codificar a mensagem na URL. | `index.html` L590–L593 | 🟢 |
| Segurança | Links externos com `target="_blank"` e `rel="noopener"`. | L264, L296, L382 | 🟢 |
| Portabilidade | Nenhuma chamada de API; o envio depende do app/site WhatsApp do cliente. | L574–L594; ausência de `fetch` | 🟢 |
| Privacidade | Nenhum dado pessoal é coletado ou armazenado pelo app; a mensagem vai apenas para o WhatsApp. | L575–L588; ausência de storage | 🟢 |
| Acessibilidade | Botões/âncoras têm rótulos; o aria-label do gin é atualizado no bootstrap. | L2674–L2681, L382–L385 | 🟢 |
| Compatibilidade | Deep link `wa.me` suportado por navegadores/aparelhos móveis. | L407, L590–L593 | 🟡 |

## Critérios de Aceitação

```gherkin
🟢 Cenário: mensagem do caso de referência
Dado a sacolinha com 1 Moqueca de Peixe (R$ 140,00), 1 jarra de suco de acerola (R$ 15,00) e 2 Sprite Lata (R$ 7,00 cada)
Quando a mensagem do pedido é gerada
Então o texto contém as três linhas, "Total: R$ 169,00" e abre uma URL wa.me com o texto codificado

🟢 Cenário: linha com variante e gin
Dado uma linha "Caipirinha de Limão" (variante Vodka, com gin) com quantidade 2 e subtotal R$ 60,00
Quando a mensagem é formatada
Então a linha exibe "2x Caipirinha de Limão (Vodka, com gin) — R$ 60,00"

🟢 Cenário: observação por linha
Dado uma linha com observação "sem cebola"
Quando a mensagem é formatada
Então a linha seguinte contém "Obs: sem cebola"

🟢 Cenário: observação geral
Dado uma sacolinha com itens e observação geral "mesa 12"
Quando a mensagem é formatada
Então há uma linha "Obs: mesa 12" após o total

🟢 Cenário: sem extras e sem observações
Dado uma linha sem variante, sem gin e sem observação
Quando a mensagem é formatada
Então não há parênteses de extras nem linha "Obs:"

🟢 Cenário: atualização ao alterar o carrinho
Dado o botão de pedido da sacolinha
Quando o cliente altera a quantidade de uma linha
Então o href do botão e o total exibido são atualizados

🟢 Cenário: links fixos
Dado os botões de WhatsApp do hero e do rodapé
Quando a página inicializa
Então ambos apontam para o WhatsApp configurado sem parâmetro text

🟢 Cenário: observação geral ao digitar
Dado o diálogo da sacolinha aberto
Quando o cliente digita no campo de observação geral
Então o href do botão é atualizado sem re-renderizar as linhas

🟢 Cenário: conteúdo não permitido
Dado a mensagem gerada
Então ela não contém nome do cliente, endereço, forma de pagamento, taxa de entrega ou dados de mesa (exceto se digitados na observação livre)
🟢 Cenário: dados do cliente (Q6)
Dado a sacolinha e a observação livre preenchida
Quando o pedido é preparado
Então a mensagem não inclui campo estruturado de nome/mesa/endereço
E a observação livre é preservada
```

## Prioridade (MoSCoW)

| Requisito | MoSCoW | Justificativa |
|---|---|---|
| Formatar mensagem completa | Must | Caminho crítico do pedido |
| Montar e codificar URL | Must | Envio do pedido |
| Atualizar link/totais com o carrinho | Must | Consistência do que o cliente vê |
| Links fixos com o número configurado | Must | Contato da casa |
| Observações (linha e geral) | Should | Personalização |
| Texto/ARIA do gin | Should | Informação de preço |
| Nova aba segura | Should | Boa prática |
| Backend/status/confirmação | Won't | Fora do escopo atual |

## Rastreabilidade de Código

| Arquivo | Função / Classe | Cobertura |
|---|---|---|
| `index.html` | `CONFIG` (L406–L410), `WhatsAppMessage.format/orderUrl` (L574–L594) | 🟢 |
| `index.html` | `applyWhatsappLinks`, `refreshCartOrderLink` (L2674–L2681, L2806–L2810) | 🟢 |
| `index.html` | HTML dos botões de WhatsApp e da sacolinha (L264, L296, L382–L385) | 🟢 |
| `index.html` | Listener de `#cartObs` (L2914) | 🟢 |
| `README.md` | Caso de referência R$ 169,00 | 🟢 |

## Lacunas Relacionadas

- 🟢 **Q6:** manter apenas observação livre; campo opcional "mesa" fica condicionado ao uso de QR por mesa; endereço apenas com delivery.
- 🟢 **Q7:** escopo restrito a cardápio + WhatsApp, sem pagamento/entrega/status/estoque; restrição explícita de arquitetura. 🟡 Validação formal do formato com o restaurante é ação recomendada na entrega (Q12).
- 🟡 Link `wa.me` com `+` no número e abertura em app/site dependem do dispositivo; não há tratamento de falha.
- 🟡 Não há limite de tamanho total da mensagem no JS; apenas os campos de observação limitam 200.
- 🟢 Nota de gin da categoria Drinks fixa em R$ 5,00 (BR-46), embora o preço da mensagem derive de `CONFIG`.
- 🟡 Sem testes automatizados para o formato da mensagem; apenas o caso manual do README.
