# User Stories — Pedido pelo WhatsApp

> Fluxo: montar a sacolinha e enviar o pedido consolidado ao Caribe Beach Bar pelo WhatsApp.
> Gerado pelo **Redator** (Reversa 1.3.7) em 2026-12-17.
> Units relacionadas: `detalhe-item`, `sacolinha`, `pedido-whatsapp`, `identidade-contato`, `acessibilidade-navegacao`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## 1. Personas

| Persona | Perfil | Objetivo no fluxo | Confiança |
|---|---|---|---|
| **Cliente do quiosque** | Cliente final, anônimo, no celular; já consultou o cardápio. | Montar o pedido com os itens desejados e enviá-lo ao restaurante sem digitar manualmente a lista. | 🟢 (público/README); 🟡 (persona inferida) |
| **Atendente do restaurante** | Pessoa que recebe a mensagem no WhatsApp da casa. | Receber um pedido legível, com itens, opções, observações e total. | 🟡 (inferido do fluxo de negócio) |

## 2. Objetivo do fluxo

🟢 Transformar a navegação no cardápio em um pedido: o cliente escolhe variante/gin/quantidade/observação, acumula itens na sacolinha, revisa total e observações e abre o WhatsApp com **uma única mensagem** pronta. O sistema não processa pagamento, entrega ou status; o pedido é concluído no WhatsApp da casa.

## 3. User Stories

### US-01 — Adicionar um item à sacolinha
- **Como** cliente, **quero** adicionar um item com a variante, gin, quantidade e observação que escolhi, **para** montar meu pedido sem precisar repetir a escolha.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado o detalhe de "Moqueca de Peixe" com quantidade 2 e observação "sem cebola"
Quando toco em "Adicionar ao pedido"
Então o detalhe fecha, o FAB mostra 2 itens e R$ 280,00
E um toast informa "Adicionado ao pedido · 2x Moqueca de Peixe"
```

### US-02 — Ver a sacolinha e o total
- **Como** cliente, **quero** ver os itens da sacolinha, suas opções, observações e subtotais, **para** conferir o pedido antes de enviar.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado uma sacolinha com itens
Quando toco no FAB "Ver pedido"
Então vejo as linhas com nome, variante/gin, observação e subtotal
E vejo o total do pedido
```

### US-03 — Alterar quantidade ou remover itens
- **Como** cliente, **quero** aumentar, diminuir ou remover uma linha, **para** ajustar o pedido sem recomeçar.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado uma linha com quantidade 1
Quando toco em "−"
Então a linha é removida e o total é recalculado
Dado uma linha com quantidade 99
Quando tento aumentar
Então a quantidade permanece 99 e o botão "+" fica desabilitado
```

### US-04 — Acumular itens iguais
- **Como** cliente, **quero** que o mesmo item com a mesma configuração seja somado, mas que observações diferentes fiquem separadas, **para** manter o pedido organizado e fiel ao que pedi.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado uma sacolinha com 1x "Moqueca de Peixe" sem observação
Quando adiciono a mesma seleção novamente
Então existe uma linha com quantidade 2
Dado o mesmo item adicionado com observação "sem cebola"
Quando adiciono o mesmo item com observação "com cebola"
Então existem duas linhas distintas
```

### US-05 — Limpar o pedido
- **Como** cliente, **quero** limpar a sacolinha e a observação geral, **para** recomeçar o pedido.
- **Prioridade:** Should · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado uma sacolinha com itens e observação geral
Quando toco em "Limpar pedido"
Então as linhas e a observação são apagadas
E o FAB fica oculto
```

### US-06 — Conferir o total consolidado
- **Como** cliente, **quero** ver a contagem e o total corretos, **para** saber quanto vou pedir.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado 1 Moqueca de Peixe (R$ 140,00), 1 jarra de suco de acerola (R$ 15,00) e 2 Sprite Lata (R$ 7,00 cada)
Quando a sacolinha é exibida
Então o total é R$ 169,00 e o FAB mostra "Ver pedido · 4 itens · R$ 169,00"
```

### US-07 — Adicionar observação geral
- **Como** cliente, **quero** escrever uma observação geral (ex.: "mesa 12"), **para** complementar o pedido.
- **Prioridade:** Should · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado o diálogo da sacolinha aberto
Quando digito "mesa 12" na observação geral
Então o link do pedido é atualizado com "Obs: mesa 12"
E as linhas não são re-renderizadas
```

### US-08 — Enviar o pedido ao WhatsApp
- **Como** cliente, **quero** tocar em "Pedir no WhatsApp" e enviar uma única mensagem com todos os itens, opções, observações e total, **para** fazer o pedido sem digitar nada.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado uma sacolinha com itens e eventual observação geral
Quando toco em "Pedir no WhatsApp"
Então o WhatsApp abre com a mensagem formatada:
  "Olá! Quero pedir pelo cardápio online:"
  linhas "Nx <item> (<extras>) — R$ <subtotal>"
  "Total: R$ <total>"
  e "Obs: <observação geral>" se houver
```

### US-09 — Continuar escolhendo
- **Como** cliente, **quero** voltar ao cardápio a qualquer momento, **para** adicionar mais itens sem perder a sacolinha.
- **Prioridade:** Should · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado o diálogo da sacolinha aberto
Quando toco em "Continuar escolhendo"
Então volto ao cardápio com a sacolinha preservada
```

### US-10 — Saber o que o site faz (e o que não faz)
- **Como** cliente, **quero** entender que o pedido é concluído no WhatsApp e que o site não cobra nem confirma pagamento, **para** não esperar uma confirmação que não existe.
- **Prioridade:** Should · **Confiança:** 🟢 (comportamento) / 🟢 (Q7: escopo restrito confirmado)
- **Critérios de aceitação:**
```gherkin
Dado que toco em "Pedir no WhatsApp"
Então sou levado ao WhatsApp da casa com o texto do pedido
E não há cobrança, pagamento, escolha de entrega ou confirmação dentro do site
```

### US-11 — Montar o pedido pelo teclado
- **Como** cliente que usa teclado, **quero** adicionar/editar/limpar e abrir a sacolinha com foco previsível, **para** concluir o pedido sem mouse.
- **Prioridade:** Should · **Confiança:** 🟢 (implementação) / 🟢 (Q11: meta WCAG 2.1 AA; auditoria formal não obrigatória nesta fase)
- **Critérios de aceitação:**
```gherkin
Dado que uso apenas teclado
Quando abro o detalhe, adiciono um item e abro a sacolinha
Então o foco entra em cada diálogo e volta ao elemento de origem ao fechar
E as ações de linha mantêm o foco em um controle válido
```

## 4. Regras de negócio relevantes

| Referência | Regra | Confiança |
|---|---|---|
| BR-22 | Mesclagem por item + variante + gin + observação (máx. 99). | 🟢 |
| BR-23 | Quantidade 1..99; 0 remove; "Remover" exclui. | 🟢 |
| BR-24 | Total = soma dos subtotais; contagem = soma das quantidades. | 🟢 |
| BR-25 | Sacolinha só em memória; recarregar esvazia. | 🟢 |
| BR-26 | Limpar apaga linhas e observação geral (não reseta contador interno). | 🟢 |
| BR-27 | FAB oculto se vazio; rótulo com contagem/total. | 🟢 |
| BR-28 | Linhas guardam snapshot de nome/preço/foto. | 🟢 |
| BR-29/BR-30 | Mensagem única com itens/extras/obs/total; sem nome/endereço/pagamento. | 🟢 |
| BR-31/BR-32 | Deep link `wa.me` com `text`; links fixos sem texto. | 🟢 |
| BR-33/BR-34 | Sem backend/status/pagamento/entrega/estoque no sistema. | 🟢 |
| BR-40 | Instagram duplicado fora de `CONFIG` (contato). | 🟢 |

## 5. Fora de escopo deste fluxo

- 🟡 Pagamento, entrega, taxa, troco, status do pedido e histórico — não existem no legado.
- 🟡 Cadastro/login/endereço — não existem.
- 🟡 Controle de estoque/disponibilidade — não existe.
- 🟢 Envio efetivo da mensagem: acontece no WhatsApp, fora do sistema.

## 6. Diretrizes de conteúdo e UX observadas

- 🟢 O termo "sacolinha" é usado na interface e no README para o carrinho.
- 🟢 O botão final diz "Pedir no WhatsApp"; a barra exibe o total ao lado.
- 🟢 O toast confirma a adição; feedback de quantidade é `aria-live`.
- 🟢 A sacolinha tem estado vazio com orientação "Volte ao cardápio, toque em um item e adicione ao pedido".
- 🟢 Observações têm placeholder do tipo "Ex.: sem cebola, mesa 12" e "Ex.: mesa 12, entregar na areia…".

## 7. Rastreabilidade

| História | Units | Regras | ADRs | Código principal |
|---|---|---|---|---|
| US-01 | detalhe-item, sacolinha | BR-15..BR-22 | 0002, 0004 | `index.html:597-616,2744-2855` |
| US-02/03/04/05/06/07/09 | sacolinha, pedido-whatsapp | BR-22..BR-28 | 0001, 0002, 0004, 0006 | `index.html:521-571,2619-2651,2799-2868` |
| US-08 | pedido-whatsapp, sacolinha | BR-29..BR-33 | 0001, 0004, 0006 | `index.html:574-594,2806-2810` |
| US-10 | pedido-whatsapp | BR-30, BR-33, BR-34 | 0001, 0004 | `index.html:574-594` |
| US-11 | acessibilidade-navegacao, sacolinha, detalhe-item | — | — | `index.html:2724-2741,2920-2937` |

## 8. Lacunas e perguntas em aberto

- 🟢 **Q5:** persistir a sacolinha em `localStorage` com expiração curta (ex.: mesmo dia) e limpar após o envio; reaproveitar pedido anterior fica fora de escopo.
- 🟢 **Q6:** manter apenas observação livre; campo opcional "mesa" só se o pedido for por mesa via QR; endereço apenas com delivery.
- 🟢 **Q7:** escopo restrito a cardápio + WhatsApp; sem pagamento, entrega, status, estoque ou pedido mínimo.
- 🟢 **Q9:** não exibir horário/telefone/endereço completo por enquanto.
- 🟢 **Q8:** manter gin desabilitado com dica; corrigir o README.
- 🟡 Sem testes automatizados do fluxo; caso de referência manual R$ 169,00.
- 🟡 Auditoria WCAG formal não é obrigatória nesta fase (Q11); boas práticas mantidas.
