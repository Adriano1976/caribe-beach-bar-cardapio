# Domínio — caribe-beach-bar-cardapio

> Gerado pelo **Detetive** (Reversa 1.3.7) em 2026-12-17
> Fontes: código de `index.html`/`fonte/index.html`, `README.md`, `docs/informacoes-coletadas.md`, `netlify.toml`, workflow, `git log`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA
> **Atualização de validação (Revisor, 2026-12-17):** as 13 perguntas foram respondidas em `questions.md`; as decisões Q1–Q13 estão refletidas nas specs das units. Onde uma lacuna abaixo foi respondida, prevalecem as decisões e a seção 7.

## 1. Contexto de negócio

🟢 O **Caribe Beach Bar** é um quiosque/bar de praia na orla da Aruana, em Aracaju/SE, e o software é seu **cardápio digital**. 🟢 O objetivo registrado no `README.md` é permitir que o cliente veja produtos, descrições e preços no celular e **monte o pedido**, enviando-o ao WhatsApp do restaurante em uma única mensagem. 🟢 O público é o cliente final do quiosque (acesso pelo celular, sem login). 🟢 O dono/mantenedor edita o cardápio no próprio HTML e publica via Netlify.

🟢 Não há servidor de aplicação, banco de dados, cadastro de usuários, painel administrativo, pagamento online, entrega ou controle de estoque no escopo do sistema.

## 2. Glossário

| Termo | Definição | Evidência | Confiança |
|---|---|---|---|
| **Cardápio / Catálogo** | Conjunto de categorias, grupos, itens e variantes exibido ao cliente. | `class MenuCatalog`, `MENU_DATA` | 🟢 |
| **Categoria** | Agrupamento de topo (Sucos, Almoço, Petiscos, Coquetéis & Drinks, Bebidas, Caldinho/Pastéis/Porções). | `class Category`; L627–L2526 | 🟢 |
| **Grupo** | Subdivisão da categoria (ex.: Cervejas, Destilados, Pastéis). Pode ter nome vazio. | `class MenuGroup`; L465–L474 | 🟢 |
| **Item** | Produto vendido (ex.: Moqueca de Peixe, caipirinha). Tem id estável, preço ou variantes, foto e descrição opcionais. | `class MenuItem`; L433–L463 | 🟢 |
| **Variante** | Opção do item com preço próprio (ex.: Copo/Jarra; Com/Sem álcool; Vodka/Sem álcool; Sem/Com queijo). | `class Variant`; L423–L429 | 🟢 |
| **Gin** | Acréscimo opcional de R$ 5,00 em variantes marcadas com `allowsGin`. | `CONFIG.ginExtraCents`; `allowsGin` | 🟢 |
| **Prefixo de pedido** | Texto anteposto ao nome do item na sacolinha/mensagem (ex.: "Suco de ", "Pastel "). | `orderPrefix`, `orderName`; L441–L447 | 🟢 |
| **Sacolinha / Pedido** | Carrinho em memória com linhas, quantidades, observações e total; representa o pedido em construção. | `class Cart`; L546–L571 | 🟢 |
| **Linha de Sacolinha** | Item concreto no pedido (item + variante + gin + observação + quantidade). | `class CartLine`; L521–L543 | 🟢 |
| **Seleção de Pedido** | Escolha em andamento na tela de detalhe antes de adicionar à sacolinha. | `class OrderSelection`; L597–L616 | 🟢 |
| **Observação** | Texto livre do cliente por linha (ex.: "sem cebola") ou geral no pedido (ex.: "mesa 12"). | L347, L376, L575–L587 | 🟢 |
| **Mensagem de pedido** | Texto formatado com itens, extras, observações e total, enviado ao WhatsApp via deep link. | `WhatsAppMessage`; L574–L594 | 🟢 |
| **Categoria "todos"** | Estado especial dos chips que exibe todas as categorias. | L2668, L503–L515 | 🟢 |
| **Configuração da Casa** | Constantes de negócio: URL do WhatsApp, valor do gin e quantidade máxima. | `CONFIG`; L406–L410 | 🟢 |
| **Item com variantes** | Item cujo preço não é único: `priceCents` é `null` e o preço vem da variante escolhida. | L653–L664; 22 itens | 🟢 |
| **Foto ilustrativa** | Imagem do item/categoria; o rodapé avisa que são meramente ilustrativas. | L300, `photo`, `img` | 🟢 |

## 3. Regras de negócio

### 3.1 Catálogo e preços

| ID | Regra | Evidência | Confiança |
|---|---|---|---|
| BR-01 | O catálogo tem 6 categorias, 13 grupos, 124 itens, 44 variantes e 124 fotos. | `MENU_DATA`; análise programática | 🟢 |
| BR-02 | Todo preço é armazenado em **centavos** (inteiro) e formatado como `R$ 1.234,56` apenas na exibição. | `Money.format` L413–L419; README | 🟢 |
| BR-03 | Item com variantes tem `priceCents = null`; item sem variantes tem preço próprio. | L433–L456; dados (22 com variantes, 102 sem) | 🟢 |
| BR-04 | O nome do item na sacolinha/mensagem é `orderPrefix + name`; o prefixo do item sobrescreve o do grupo. | L441–L447; ex.: `Pastel Misto Presunto e Queijo` | 🟢 |
| BR-05 | Cada variante tem rótulo, preço e a marcação `allowsGin`. | L423–L429 | 🟢 |
| BR-06 | O rótulo do detalhe é a categoria ou `categoria · grupo` quando o grupo tem nome diferente do título. | L448–L452 | 🟢 |
| BR-07 | Descrição é opcional (vazia em 101 de 124 itens); foto é opcional no modelo, embora os 124 itens atuais tenham foto. | L437–L438; dados | 🟢 |
| BR-08 | Notas de categoria e grupo são exibidas quando presentes. | L2584, L2595–L2598; notas de Almoço e Drinks | 🟢 |

### 3.2 Busca e filtros

| ID | Regra | Evidência | Confiança |
|---|---|---|---|
| BR-09 | A busca é substring, sem diferenciar caixa/acento, sobre **nome + descrição + nome do grupo + título da categoria**; não considera variantes nem id. | L457–L462, L619–L621 | 🟢 |
| BR-10 | O filtro de categoria aceita `"todos"` ou o id exato; categoria e busca são cumulativas. | L2668, L503–L515 | 🟢 |
| BR-11 | Só aparecem categorias/grupos com pelo menos um item visível. | L503–L515 | 🟢 |
| BR-12 | Os chips mostram a contagem total de cada categoria, independentemente da busca. | L2550–L2558 | 🟢 |
| BR-13 | Quando há termo, mostra-se a contagem "N item(ns) encontrado(s)"; quando nada é encontrado, aparece o estado vazio com botão para ver o cardápio completo. | L2692–L2705, L285–L289 | 🟢 |
| BR-14 | O termo encontrado é destacado (`<mark>`) na primeira ocorrência do nome e da descrição. | L2540–L2547, L2572–L2573 | 🟢 |

### 3.3 Detalhe, variantes e gin

| ID | Regra | Evidência | Confiança |
|---|---|---|---|
| BR-15 | A seleção começa na primeira variante, quantidade 1 e gin desligado. | L597–L603 | 🟢 |
| BR-16 | Gin só é permitido quando a variante selecionada tem `allowsGin`; trocar para variante sem gin desliga a marcação. O acréscimo é `CONFIG.ginExtraCents` (R$ 5,00). | L604–L610, L453–L456, L408 | 🟢 |
| BR-17 | Para item com ao menos uma variante de gin, a linha de gin aparece no detalhe; em variante sem álcool, o checkbox fica **desabilitado** com a dica "Disponível na opção com álcool" (em itens sem nenhuma variante de gin, a linha fica oculta). | L446, L2764, L2768–L2772, L329–L336 | 🟢 |
| BR-18 | A quantidade é limitada entre 1 e 99 (`CONFIG.maxQuantity`), com botões desabilitados nos limites. | L611–L613, L409, L2775–L2777 | 🟢 |
| BR-19 | O preço do detalhe = preço da variante (ou do item) + gin; o total do botão = preço unitário × quantidade. | L453–L456, L614–L615, L2773–L2779 | 🟢 |
| BR-20 | A observação do item é limpa (espaços colapsados/trim) ao adicionar; o campo HTML limita 200 caracteres. | L2849, L622, L347 | 🟢 |
| BR-21 | Nove itens oferecem gin, todos da categoria Coquetéis & Drinks. | Dados: 9 variantes `allowsGin` | 🟢 |

### 3.4 Sacolinha e totais

| ID | Regra | Evidência | Confiança |
|---|---|---|---|
| BR-22 | Linhas com mesma combinação item + variante + gin + observação são mescladas (quantidades somadas, limitadas a 99); combinações diferentes viram linhas separadas. | L533–L535, L551–L560 | 🟢 |
| BR-23 | Alterar quantidade: mínimo 1 (abaixo disso a linha é removida); máximo 99. "Remover" exclui a linha. | L563–L569 | 🟢 |
| BR-24 | Total da sacolinha = soma dos subtotais (`unitCents × quantity`); a contagem exibida no FAB soma as quantidades. | L536, L548–L550, L534–L540 | 🟢 |
| BR-25 | A sacolinha existe apenas em memória; recarregar a página esvazia o pedido. Não há persistência, cookies ou storage. | L546–L571; ausência de storage | 🟢 |
| BR-26 | "Limpar pedido" esvazia as linhas e a observação geral; o contador interno de ids não é reiniciado (comportamento interno). | L570, L2907–L2913 | 🟢 |
| BR-27 | O FAB fica oculto quando a sacolinha está vazia e exibe contagem + total quando há itens. | L2799–L2805 | 🟢 |
| BR-28 | Linhas mantêm uma **cópia** de nome/preço/foto do momento da inclusão; o preço da linha não é recalculado depois. | L521–L532 | 🟢 |

### 3.5 Pedido e WhatsApp

| ID | Regra | Evidência | Confiança |
|---|---|---|---|
| BR-29 | O pedido é consolidado em **uma única mensagem**: cabeçalho, linhas com quantidade/nome/extras/subtotal, observações por linha, total e observação geral opcional. | L575–L588 | 🟢 |
| BR-30 | A mensagem não inclui nome do cliente, endereço, forma de pagamento, entrega ou taxa. | L575–L588 | 🟢 |
| BR-31 | O envio é um deep link `https://wa.me/+5579998497510?text=<mensagem codificada>`; o número/URL fica em `CONFIG`. | L406–L410, L590–L593 | 🟢 |
| BR-32 | Os botões fixos de WhatsApp do hero e do rodapé abrem a conversa **sem** texto; somente o botão da sacolinha leva a mensagem do pedido. | L264, L296, L2674–L2677, L2806–L2809 | 🟢 |
| BR-33 | Não há backend de pedidos, status, pagamento, validação de disponibilidade ou confirmação; o sistema termina ao abrir o WhatsApp. | Ausência de `fetch`/XHR/backend; L574–L594 | 🟢 |
| BR-34 | Não há pedido mínimo, controle de estoque, disponibilidade por horário ou taxa de serviço. | Ausência no código/dados | 🟢 |
| BR-35 | `CONFIG` é congelado (`Object.freeze`). | L406 | 🟢 |

### 3.6 Identidade, contato e privacidade

| ID | Regra | Evidência | Confiança |
|---|---|---|---|
| BR-36 | O site exibe nome, localização resumida (orla da Aruana — Aracaju/SE), slogan, Instagram (@caribeachbar), WhatsApp, versículo e aviso de preços/fotos ilustrativas. | L256–L302; README | 🟢 |
| BR-37 | O site **não** exibe horário de funcionamento, telefone fixo, endereço completo, avaliações, biografia nem nomes de proprietários. | HTML; `docs/informacoes-coletadas.md` (preferência e ausência) | 🟢 |
| BR-38 | Não há cadastro, login, coleta de dados pessoais, cookies, analytics ou rastreamento. | Ausência no código; sem storage/fetch | 🟢 |
| BR-39 | O catálogo e os contatos são públicos por natureza (HTML estático). | Arquitetura estática | 🟢 |
| BR-40 | O Instagram está duplicado em dois links fixos, fora de `CONFIG`; o WhatsApp é centralizado. | L265, L297, L407 | 🟢 |

### 3.7 Operação e manutenção

| ID | Regra | Evidência | Confiança |
|---|---|---|---|
| BR-41 | Alterar preço/item exige editar os dados no HTML (preço em centavos) e republicar. | README "Como atualizar"; L627–L2526 | 🟢 |
| BR-42 | A publicidade é feita por push na branch `main`; a Netlify publica a raiz sem build. | README; `netlify.toml`; commit `4062d0d` | 🟢 |
| BR-43 | O workflow de pacotes descompacta zips em `pacotes/` e commita `assets/`, `fonte/`, `fotos-originais/` e `docs/` no repositório. | Workflow; commits `88da716`, `6f88442`, `865a60e` | 🟢 |
| BR-44 | O README descreve o site como "um único index.html ... com as imagens em assets/", mas o artefato publicado embute as imagens em base64; o `fonte/index.html` é que referencia `assets/`. | README L17; `index.html` raiz (134 `data:image/`); `fonte/index.html` (134 refs a `assets/`) | 🟢 (inconsistência) |
| BR-45 | O README orienta "colocar a foto em assets/" para atualizar; Q1 confirmou que o raiz é gerado fora do repositório (IA/Muse) e que a reimplementação deve ter build reproduzível; corrigir o README. | README; Q1 | 🟢 (processo) / 🟡 (README a corrigir) |
| BR-46 | A nota da categoria Drinks repete "R$ 5,00" como texto fixo; alterar `CONFIG.ginExtraCents` não atualiza essa nota automaticamente. | L1374; L406–L410 | 🟢 |

## 4. Máquinas de estado

🟢 Não há campo de `status` em entidade persistida. Existem estados derivados de UI e do ciclo de pedido; ver `state-machines.md` para:
- seleção de pedido (detalhe);
- overlay de detalhe/sacolinha;
- sacolinha e linha de sacolinha;
- filtro/busca;
- toast.

## 5. Lacunas e perguntas de negócio (respondidas — ver seção 7)

| ID | Lacuna | Pergunta sugerida | Confiança |
|---|---|---|---|
| L-01 | Política de persistência do pedido | Q5: persistir em `localStorage` com expiração curta (ex.: mesmo dia) e limpar após envio; reaproveitar pedido anterior fora de escopo. | 🟢 (Q5) |
| L-02 | Coleta de dados do cliente | Q6: apenas observação livre; campo opcional "mesa" somente se QR por mesa; endereço apenas com delivery. | 🟢 (Q6) |
| L-03 | Fonte autoritativa do cardápio | Q2: transcrição do cardápio físico (2026-12-12); preços a conferir item a item. | 🟢 (Q2) |
| L-04 | Atualização de imagens no artefato publicado | Q1: editar fonte+assets e executar o empacotamento (externo atualmente; build reproduzível na reimplementação). | 🟢 (Q1) |
| L-05 | Horário/endereço/telefone | Q9: não exibir por enquanto; aguardar confirmação oficial do restaurante. | 🟢 (Q9) |
| L-06 | Pagamento/entrega | Q7: escopo restrito a cardápio + WhatsApp; sem pagamento/entrega/status/estoque. | 🟢 (Q7) |
| L-07 | Disponibilidade/estoque | Q7: fora do escopo confirmado. | 🟢 (Q7) |
| L-08 | Reaproveitamento de pedido | Q5: reaproveitar pedido anterior fica fora de escopo. | 🟢 (Q5) |
| L-09 | "Com gin" vs. "sem álcool" | Q8: manter gin desabilitado com dica; corrigir o README. | 🟢 (Q8) |
| L-10 | Origem do cardápio de 124 itens | Q2: transcrição do cardápio físico fornecida em 2026-12-12; materialização apenas em `MENU_DATA`. | 🟢 (Q2) |

## 6. Rastreabilidade das regras

- Catálogo/preço: `catalogo.md`, `data-dictionary.md`.
- Busca/filtro: `busca-filtros.md`.
- Detalhe/gin: `detalhe-item.md`.
- Sacolinha/totais: `sacolinha.md`.
- Mensagem/WhatsApp: `pedido-whatsapp.md`.
- Identidade/contato: `identidade-contato.md`.
- Ciclo de operação/publicação: `empacotamento-publicacao.md`.
- ADRs: `adrs/0001` a `adrs/0008`.

## 7. Decisões validadas pelo usuário (Revisor, 2026-12-17)

| Q | Tema | Decisão |
|---|---|---|
| Q1 | Geração/empacotamento | O `index.html` raiz é gerado fora do repositório por processo assistido por IA (Muse) a partir de `fonte/index.html` + `assets/`, com imagens base64/favicon/OG, e enviado via navegador; sem script versionado; a reimplementação deve ter build reproduzível. |
| Q2 | Fonte do cardápio | Fonte autoritativa = transcrição do cardápio físico (124 itens, 6 categorias) fornecida em 2026-12-12; atualização manual pelo desenvolvedor (Adriano), a pedido do restaurante, até 2 atualizações/mês; preços aguardam conferência item a item (variantes de pastéis). |
| Q3 | Pacotes | Fluxo `pacotes/` usado uma única vez na carga inicial (194 arquivos); não é recorrente; documentar como carga eventual ou remover. |
| Q4 | Publicação | Publicar apenas o cardápio (raiz com `index.html`, `og-cover.jpg`, `favicon-logo.png`); restringir a saída ou bloquear as pastas de manutenção; repositório permanece público. |
| Q5 | Sacolinha | Persistir em `localStorage` com expiração curta (ex.: mesmo dia) e limpar após o envio; sem backend; reaproveitar pedido anterior fora de escopo. |
| Q6 | Dados do cliente | Manter apenas observação livre; campo opcional "mesa" somente se houver pedido por mesa via QR; endereço apenas com delivery. |
| Q7 | Escopo | Restrito a consultar cardápio e enviar mensagem pelo WhatsApp; sem pagamento, entrega, status, estoque, disponibilidade ou pedido mínimo; sem backend/banco/autenticação; custo zero e sem comissão. |
| Q8 | Gin | Manter o comportamento atual: linha visível, checkbox desabilitado e dica em variante sem álcool; corrigir o README. |
| Q9 | Contato | Não exibir horário, telefone fixo e endereço completo por enquanto; aguardar confirmação oficial do restaurante. |
| Q10 | Busca | Na reimplementação, indexar labels de variante e de grupo; não indexar id do item. |
| Q11 | Acessibilidade | Meta WCAG 2.1 AA (sem auditoria formal obrigatória nesta fase); navegadores modernos dos últimos 2 anos; degradar sem quebrar o pedido. |
| Q12 | Contrato WhatsApp | Formato atual não validado formalmente pelo atendimento; tratá-lo como contrato vigente, validar com o restaurante na entrega e versionar mudanças. |
| Q13 | Catálogo | Validar dados em build/teste (ids únicos, preço presente/não negativo, variantes completas, foto existente) e ter ids explícitos/estáveis para grupos e variantes, sem mudar o comportamento visível. |
