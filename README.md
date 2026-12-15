# Caribe Beach Bar — Cardápio Online

Cardápio digital do Caribe Beach Bar, quiosque de praia na orla da Aruana, em Aracaju (SE), para clientes verem produtos, descrições e preços no celular e montarem o pedido.

## O que tem

- 124 itens em seis categorias, cada um com foto própria
- Busca e filtros por categoria
- Detalhe do item ao tocar: variantes (copo/jarra, sem/com queijo etc.), quantidade e observação
- Sacolinha com vários itens: o cliente monta o pedido, confere o total e envia **uma única mensagem** para o WhatsApp do restaurante
- Drinks com opção de gin (+R$ 5,00); a opção some nos itens sem álcool
- Instagram: [@caribeachbar](https://www.instagram.com/caribeachbar/)
- Pedidos pelo WhatsApp: (79) 99849-7510

## Como é construído

Página estática em um único `index.html` (HTML, CSS e JavaScript), com as imagens em `assets/`. Sem servidor, sem banco de dados e sem etapa de build — é só abrir o arquivo ou publicar a pasta em qualquer hospedagem estática.

O código segue quatro orientações:

- **Orientação a objetos** — classes `MenuItem`, `Variant`, `Category`, `MenuCatalog`, `Cart`/`CartLine` e `WhatsAppMessage`; preço em centavos (número), foto dentro do item, id estável por item.
- **Padrão de projeto** — camadas nomeadas em estilo MVC: Model (dados e regras, sem tocar na tela), View (funções puras que devolvem HTML) e Controller (único bloco que conhece o DOM, com delegação de eventos).
- **Alta coesão** — uma responsabilidade por função/classe: filtrar, montar HTML, calcular total e formatar a mensagem do WhatsApp são peças separadas.
- **Baixo acoplamento** — nada de strings mágicas: a regra do gin é a propriedade `allowsGin` da variante, o clique usa o id do item e o número do WhatsApp fica numa constante única (`CONFIG`), usada pelo topo, rodapé e sacolinha.

## Como atualizar

- **Preço ou item novo:** editar os dados no bloco Model do `index.html` (preço sempre em centavos) e colocar a foto em `assets/`.
- **Trocar o WhatsApp:** editar só a constante em `CONFIG`.
- **Publicar:** enviar para a branch `main`; com o Netlify conectado a este repositório, o site atualiza sozinho a cada envio.

## Teste de referência

Moqueca de Peixe (R$ 140,00) + jarra de suco de acerola (R$ 15,00) + 2 Sprite Lata (R$ 14,00) = **R$ 169,00**, numa única mensagem de WhatsApp.
