# User Stories — Consulta ao Cardápio

> Fluxo: descoberta e leitura do cardápio digital do Caribe Beach Bar.
> Gerado pelo **Redator** (Reversa 1.3.7) em 2026-12-17.
> Units relacionadas: `catalogo`, `busca-filtros`, `detalhe-item`, `identidade-contato`, `acessibilidade-navegacao`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## 1. Personas

| Persona | Perfil | Objetivo no fluxo | Confiança |
|---|---|---|---|
| **Cliente do quiosque** | Cliente final do Caribe Beach Bar (orla da Aruana, Aracaju/SE), acessando pelo celular, sem login. | Descobrir itens, ver fotos/descrições/preços e entender o que pode pedir. | 🟢 (público e contexto); 🟡 (persona inferida do README) |
| **Mantenedor do cardápio** | Pessoa com acesso ao repositório que edita/precisa manter o conteúdo. | Garantir que os dados exibidos correspondam ao cardápio da casa. | 🟢 (papel operacional); 🟡 (detalhes de permissão no GitHub) |

## 2. Objetivo do fluxo

🟢 Permitir que o cliente encontre o que quer no cardápio com o mínimo de toques, entenda preços e opções (variantes e gin) e decida o que colocar no pedido — tudo sem criar conta, instalar app ou depender de atendimento. A consulta alimenta o fluxo seguinte de montagem do pedido (`pedido-pelo-whatsapp.md`).

## 3. User Stories

### US-01 — Abrir e navegar pelo cardápio
- **Como** cliente do quiosque, **quero** ver o cardápio organizado em categorias e grupos, **para** localizar rapidamente o tipo de item que desejo.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado que abro o cardápio no celular
Quando a página é carregada
Então vejo o catálogo com as 6 categorias e os itens de cada uma
E os chips exibem "Tudo" com 124 itens e a contagem de cada categoria
```

### US-02 — Buscar um item pelo nome ou descrição
- **Como** cliente, **quero** digitar um termo (ex.: "camarão", "moqueca") e ver os itens correspondentes, **para** não precisar percorrer o cardápio inteiro.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado que estou no cardápio
Quando digito "camarao" (ou "Camarão"/"CAMARÃO")
Então são exibidos os itens que contêm o termo em nome, descrição, grupo ou categoria
E o termo encontrado é destacado no nome/descrição
```

### US-03 — Filtrar por categoria
- **Como** cliente, **quero** tocar em uma categoria (chips) e ver apenas aquela seção, **para** reduzir o conteúdo exibido.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado que estou no cardápio
Quando toco no chip "Bebidas"
Então vejo apenas os itens da categoria Bebidas
E o chip fica marcado como selecionado (aria-pressed="true")
E a página rola até a seção de Bebidas
```

### US-04 — Combinar busca e categoria
- **Como** cliente, **quero** filtrar por categoria e ainda buscar dentro dela, **para** encontrar um item específico mais rápido.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado que o chip "Sucos" está selecionado
Quando digito "morango"
Então vejo somente os itens de Sucos que casam com "morango"
E os chips mantêm suas contagens totais
```

### US-05 — Ver detalhes e opções do item
- **Como** cliente, **quero** tocar em um item e ver foto, descrição, variantes (ex.: Copo/Jarra), quantidade e opção de gin, **para** saber exatamente o que estou escolhendo antes de adicionar.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado que estou no cardápio
Quando toco em "Moqueca de Peixe"
Então o detalhe exibe nome, preço R$ 140,00 e descrição
Dado o item "Acerola"
Quando abro o detalhe
Então vejo as opções Copo R$ 7,00 e Jarra R$ 15,00
```

### US-06 — Entender o acréscimo de gin
- **Como** cliente, **quero** ver a opção de gin apenas quando aplicável e saber o valor extra, **para** decidir se desejo o acréscimo.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado o item "Caipirinha de Limão" com variante "Vodka" que permite gin
Quando abro o detalhe
Então vejo "Com gin" com o acréscimo de R$ 5,00
E ao selecionar a variante "Sem álcool" o checkbox de gin fica desabilitado com a dica "Disponível na opção com álcool."
E em itens sem nenhuma variante de gin (ex.: Sucos) a linha de gin não é exibida
```

### US-07 — Saber que não há resultados e recomeçar
- **Como** cliente, **quero** ser avisado quando uma busca não encontra nada e poder voltar ao cardápio completo, **para** não ficar preso em uma tela vazia.
- **Prioridade:** Must · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado que digito um termo sem correspondência (ex.: "zzzz")
Quando a busca é aplicada
Então vejo a mensagem "Nada por aqui…" e o botão "Ver cardápio completo"
Quando toco no botão
Então o cardápio completo volta a ser exibido
```

### US-08 — Ver contato e localização da casa
- **Como** cliente, **quero** ver o nome, a localização, o WhatsApp e o Instagram do Caribe Beach Bar, **para** saber onde estou e como falar com a casa.
- **Prioridade:** Should · **Confiança:** 🟢
- **Critérios de aceitação:**
```gherkin
Dado que abro a página
Então vejo "Caribe Beach Bar", "Orla da Aruana · Aracaju/SE" e os links de WhatsApp e @caribeachbar
E os links de WhatsApp apontam para o número configurado
```

### US-09 — Consultar com teclado/leitor de tela
- **Como** cliente que usa teclado ou leitor de tela, **quero** navegar pelos chips, itens e detalhes com foco previsível e informações anunciadas, **para** conseguir consultar o cardápio sem mouse.
- **Prioridade:** Should · **Confiança:** 🟢 (implementação) / 🟢 (Q11: meta WCAG 2.1 AA; auditoria formal não obrigatória nesta fase)
- **Critérios de aceitação:**
```gherkin
Dado que uso apenas teclado
Quando percorro os chips e itens
Então o foco é visível e segue a ordem lógica
E ao fechar o detalhe o foco volta ao item de origem
E contagem/quantidade são anunciadas por live regions
```

## 4. Regras de negócio relevantes

| Referência | Regra | Confiança |
|---|---|---|
| BR-01/BR-02/BR-03 | Catálogo de 124 itens; preços em centavos; item com variantes tem preço por variante. | 🟢 |
| BR-04 | Nome de pedido com prefixo; override de item. | 🟢 |
| BR-09 | Busca sem acento/caixa em nome, descrição, grupo e categoria (não em variantes/id). | 🟢 |
| BR-10/BR-11 | Categoria + busca cumulativas; omitir categorias/grupos vazios. | 🟢 |
| BR-12/BR-13/BR-14 | Chips com contagem total; contagem de resultados; estado vazio; destaque. | 🟢 |
| BR-15..BR-21 | Seleção inicial, gin permitido/bloqueado, quantidade 1..99, preço/total, observação. | 🟢 |
| BR-36/BR-37 | Identidade e contato exibidos; ausência de horário/endereço completo/biografia. | 🟢 |
| BR-38 | Sem coleta de dados pessoais/cookies/analytics. | 🟢 |

## 5. Fora de escopo deste fluxo

- 🟢 Adicionar à sacolinha, alterar quantidades e enviar o pedido (ver `pedido-pelo-whatsapp.md`).
- 🟢 Edição do cardápio pelo mantenedor (operação de repositório/deploy).
- 🟢 Login, cadastro, histórico, avaliações e pagamento não existem no legado; Q7 confirmou que pagamento/entrega/status/estoque ficam fora do escopo.

## 6. Diretrizes de conteúdo e UX observadas

- 🟢 Tom da marca: praia, "Pé na areia, sabor de praia"; imagens tropicais.
- 🟢 Fotos ilustrativas com aviso no rodapé; preços conforme o cardápio da casa.
- 🟢 Sem biografia nem nomes de proprietários (preferência registrada em `docs/informacoes-coletadas.md`).
- 🟡 A linguagem de busca é pt-BR; não há suporte multilíngue.

## 7. Rastreabilidade

| História | Units | Regras | ADRs | Código principal |
|---|---|---|---|---|
| US-01 | catalogo, busca-filtros, identidade-contato | BR-01, BR-36 | 0001, 0002 | `index.html:627-2526,2549-2606,2668-2721` |
| US-02/03/04 | busca-filtros, catalogo | BR-09..BR-14 | 0003 | `index.html:457-518,2535-2606,2668-2721` |
| US-05/06 | detalhe-item, catalogo, acessibilidade-navegacao | BR-15..BR-21 | 0002, 0004, 0006 | `index.html:597-616,2608-2617,2744-2796` |
| US-07 | busca-filtros | BR-13 | 0003 | `index.html:2692-2721,285-289` |
| US-08 | identidade-contato | BR-36..BR-40 | 0005, 0006, 0008 | `index.html:254-302,406-410,2674-2681` |
| US-09 | acessibilidade-navegacao | — | — | `index.html:2724-2741,2920-2937` |

## 8. Lacunas e perguntas em aberto

- 🟢 **Q10:** a reimplementação deve indexar labels de variante/grupo (sem id).
- 🟢 **Q9:** não exibir horário/telefone/endereço completo por enquanto; aguardar confirmação oficial do restaurante.
- 🟢 **Q2/Q1:** fonte autoritativa = transcrição do cardápio físico; geração do artefato é externa (IA/Muse) e a reimplementação deve ter script reproduzível.
- 🟢 **Q11:** meta WCAG 2.1 AA; navegadores modernos dos últimos 2 anos; auditoria formal não obrigatória nesta fase.
- 🟢 **Q8:** gin desabilitado com dica; README a corrigir.
- 🟡 Sem testes automatizados; caso de referência manual do pedido permanece como base.
