# Alma do Sistema

> Síntese executiva do projeto, gerada por **reversa-extract-soul** em 2026-12-17.
> Base: `.reversa/context/surface.json`, amostragem leve de domínio (`index.html`, `fonte/index.html`, `README.md`, `netlify.toml`) e `git log`.
> **Atualização de validação (Revisor, 2026-12-17):** as lacunas da seção 4 foram respondidas em `questions.md`; ver decisões Q1–Q13 e as specs atualizadas.

## 1. Propósito

🟢 O **Caribe Beach Bar — Cardápio Online** é um cardápio digital estático: o cliente consulta os 124 itens (6 categorias), busca e filtra, abre o detalhe (foto, descrição, variantes, gin, quantidade e observação), monta uma sacolinha e envia todo o pedido numa única mensagem ao WhatsApp da casa. 🟡 Destina-se aos clientes do quiosque na orla da Aruana, em Aracaju/SE, que acessam pelo celular e querem ver preços e fotos sem instalar app nem criar conta. 🟢 Resolve a necessidade de um cardápio sempre disponível e de um pedido consolidado (itens, extras, observações e total) pronto para envio, sem servidor, banco de dados ou etapa de build — o projeto é publicado como arquivo estático pela Netlify.

## 2. Entidades centrais

| Entidade | O que representa no domínio | Relações diretas | Confiança |
|---|---|---|---|
| **Categoria** | Agrupamento de topo do cardápio (id, rótulo, título, tag, subtítulo, imagem e nota). | 1:N Grupos | 🟢 `class Category` (L476) |
| **Grupo** | Subdivisão de uma categoria (nome, nota, banner e prefixo de pedido). | N:1 Categoria; 1:N Itens | 🟢 `class MenuGroup` (L465) |
| **Item** | Produto do cardápio (id estável, nome, descrição, preço em centavos **ou** variantes, foto e prefixo de pedido). | N:1 Grupo; 1:N Variantes (0..N); 0..1 Foto | 🟢 `class MenuItem` (L433) |
| **Variante** | Opção do item (ex.: Copo/Jarra; Com/Sem álcool) com preço próprio e a marcação `allowsGin`. | N:1 Item | 🟢 `class Variant` (L423) |
| **Seleção de Pedido** | Estado da escolha em andamento na tela de detalhe: item, variante, gin e quantidade (1–99). | N:1 Item; N:0..1 Variante; referencia Configuração | 🟢 `class OrderSelection` (L597) |
| **Pedido (Sacolinha)** | Conjunto de linhas do pedido mantido em memória, com contagem e total. | 1:N Linhas de Pedido | 🟢 `class Cart` (L546) |
| **Linha de Pedido** | Item concretizado (item, variante, gin, observação, quantidade e subtotal); a chave de mesclagem é item + variante + gin + observação. | N:1 Pedido; N:1 Item; N:0..1 Variante | 🟢 `class CartLine` (L521) |
| **Configuração da Casa** | Constantes de negócio: URL do WhatsApp, acréscimo do gin (500 centavos) e quantidade máxima (99). | 1:1 com o sistema; usada por Item, Seleção, Pedido e mensagem | 🟢 `CONFIG` (L406) |

🟢 **Derivada:** a **Mensagem de Pedido** (`class WhatsAppMessage`, L574) é formatada a partir do Pedido e da Configuração da Casa — não é persistida nem armazenada.

```mermaid
classDiagram
    Categoria "1" --> "*" Grupo : contém
    Grupo "1" --> "*" Item : agrupa
    Item "1" --> "*" Variante : oferece
    Item "1" --> "*" LinhaDePedido : origina
    Variante "1" --> "*" LinhaDePedido : especifica
    Pedido "1" --> "*" LinhaDePedido : contém
    SelecaoDePedido --> Item : referencia
    SelecaoDePedido --> Variante : referencia
    SelecaoDePedido ..> Pedido : adiciona linha em
    ConfiguracaoDaCasa --> Item : define acréscimo de gin
    ConfiguracaoDaCasa --> Pedido : define limite de quantidade
```

## 3. Decisões fundadoras

### D1. Adotar uma aplicação estática de arquivo único, sem servidor, banco de dados ou etapa de build
- 🟢 **Evidência:** `README.md` ("Página estática em um único `index.html`... Sem servidor, sem banco de dados e sem etapa de build"); `netlify.toml` (`publish = "."`, `command = ""`); ausência de `package.json`; commit `4062d0d` adicionou `index.html` e `netlify.toml`.
- 🟢 **Implicação:** o estado é volátil (a sacolinha é só em memória), a atualização de conteúdo é uma edição no HTML e a publicação é um push na `main`; não há validação, persistência nem consulta de pedidos no servidor. *(O caráter volátil do carrinho é confirmado por `class Cart` e pela ausência de `localStorage`/`fetch`.)*
- **Confiança:** 🟢

### D2. Embutir o catálogo como dados literais no JavaScript, com preços em centavos
- 🟢 **Evidência:** `const MENU_DATA = [...]` em `index.html` L627–L2526; `class Money` (L413) com `format(cents)`; `priceCents` em itens e variantes; `README.md` ("preço sempre em centavos", "id estável por item"); commit `4062d0d` ("Cardápio online ... 124 itens ...") já trouxe os dados.
- 🟢 **Implicação:** o cardápio é versionado junto com o código; preço ou item novo exige editar o array e republicar; não há CMS, API ou banco; os ids estáveis sustentam foto, clique e mesclagem.
- **Confiança:** 🟢

### D3. Separar o código em camadas MVC declaradas, com classes de domínio e HTML gerado por funções puras
- 🟢 **Evidência:** comentários de cabeçalho em `index.html` L394–L400 e divisórias `MODEL` (L402), `VIEW` (L2531) e `CONTROLLER` (L2653); classes `MenuView`, `DetailView`, `CartView`; delegação de eventos no controller; `README.md` ("Orientação a objetos", "Padrão de projeto", "Alta coesão", "Baixo acoplamento").
- 🟢 **Implicação:** regras de negócio não tocam no DOM; a tela é re-renderizada via `innerHTML`, o que exige `escapeHtml`; o mesmo código existe em `index.html` e `fonte/index.html`, mantido por edição manual.
- **Confiança:** 🟢

### D4. Fechar o pedido via deep link do WhatsApp, com a mensagem formatada no cliente
- 🟢 **Evidência:** `WhatsAppMessage.format` e `orderUrl` (L574–L593); `CONFIG.whatsappUrl` (L407); botões com `data-whatsapp-link` (L264 e L296); `README.md` ("enviar uma única mensagem para o WhatsApp").
- 🟢 **Implicação:** não há checkout, backend de pedidos, status ou pagamento; o "contrato" do pedido é o texto gerado (itens, extras, observações, total) e depende do app WhatsApp no dispositivo do cliente; a URL/telefone fica centralizada em `CONFIG`.
- **Confiança:** 🟢

### D5. Publicar um artefato autocontido com imagens em base64 e manter uma cópia-fonte com caminhos em `assets/`
- 🟢 **Evidência:** o `index.html` do primeiro commit (`4062d0d`) já tinha 5.972.971 caracteres e 134 ocorrências de `data:image/`; `fonte/index.html` (116.870 caracteres e 134 referências a `assets/`) entrou depois, no commit `865a60e`, junto com `assets/`; o `README.md` descreve o site como um único `index.html` com as imagens em `assets/`.
- 🟢 **Implicação:** o arquivo publicado é autossuficiente, mas as duas cópias precisam ser sincronizadas; **Q1** confirmou que o processo é externo (IA/Muse) e que a reimplementação deve ter build reproduzível.
- **Confiança:** 🟢 para o fato / 🟢 para o processo (Q1)

## 4. Lacunas (respondidas na validação de 2026-12-17)

1. 🟢 **Q1 — Geração do artefato base64:** o raiz é gerado fora do repositório (ambiente externo de IA, Muse) a partir de fonte+assets, sem script; a reimplementação deve criar build reproduzível.
2. 🟢 **Q3 — Fluxo de `pacotes/`:** usado uma única vez na carga inicial; documentar como carga eventual ou remover.
3. 🟢 **Q2 — Fonte autoritativa do cardápio:** transcrição do cardápio físico (2026-12-12); atualização manual pelo desenvolvedor; preços a conferir item a item.
4. 🟢 **Q5 — Persistência do pedido:** persistir a sacolinha em `localStorage` com expiração curta e limpar após o envio; reaproveitamento fora de escopo.

## 5. Como ler esse documento

Esse `soul.md` é uma síntese e não substitui:

- `inventory.md` (Scout) para o mapeamento de superfície;
- `code-analysis.md` (Archaeologist) para detalhes módulo a módulo;
- `domain.md` (Detective) para regras de negócio implícitas;
- `architecture.md` (Architect) para diagramas C4 e ERD completo.

## 6. Decisões validadas (Revisor, 2026-12-17)

As decisões Q1–Q13 estão em `questions.md` e foram incorporadas às specs. Resumo das mudanças de alvo em relação ao legado:

- 🟢 **Q1/Q4/Q13:** build reproduzível da raiz a partir da fonte, publicação restrita ao cardápio e validação de dados/ids explícitos.
- 🟢 **Q2:** fonte autoritativa é a transcrição do cardápio físico; manutenção manual pelo desenvolvedor; preços pendentes de conferência item a item.
- 🟢 **Q3:** fluxo `pacotes/` foi uso único; manter como carga eventual ou remover.
- 🟢 **Q5:** sacolinha passa a persistir em `localStorage` com expiração curta e limpeza após envio (legado: em memória).
- 🟢 **Q6/Q7:** apenas observação livre; escopo restrito a cardápio + WhatsApp, sem backend/pagamento/entrega/status/estoque.
- 🟢 **Q8/Q9:** gin desabilitado com dica (corrigir README); contato atual mantido, sem horário/telefone fixo/endereço completo.
- 🟢 **Q10/Q11/Q12:** busca passa a indexar labels de variante/grupo; meta WCAG 2.1 AA e navegadores recentes; formato da mensagem tratado como contrato vigente, a validar com o restaurante.
