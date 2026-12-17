# ADR 0003 — Camadas MVC nomeadas e classes de domínio dentro de um único arquivo

- **Status:** Aceita (retroativa)
- **Data da decisão:** 2026-12-15 (commit `4062d0d`)
- **Decidido por:** Adriano Santos
- **Confiança:** 🟢 CONFIRMADO

## Contexto

O projeto é um único arquivo (ADR 0001/ADR 0005), mas o `README.md` registra a intenção de um código legível e evolutivo: orientação a objetos, padrão MVC, alta coesão e baixo acoplamento. Sem bundler ou módulos ES, a organização precisava ser **declarada por convenção dentro do próprio script**.

## Decisão

Separar o JavaScript em três blocos comentados — **MODEL**, **VIEW** e **CONTROLLER** — usando classes de domínio sem acesso ao DOM (`MenuItem`, `Variant`, `Category`, `MenuCatalog`, `Cart`, `CartLine`, `WhatsAppMessage`, `OrderSelection`, `Text`), funções estáticas puras de HTML (`MenuView`, `DetailView`, `CartView`) e um controller único que lê o DOM, registra listeners com delegação e aplica o estado.

## Evidências

- Cabeçalho de arquitetura em `index.html` L394–L400, com divisórias `MODEL` (L402), `VIEW` (L2531) e `CONTROLLER` (L2653).
- `README.md`, seção "Como é construído": "Orientação a objetos", "Padrão de projeto — camadas nomeadas em estilo MVC", "Alta coesão", "Baixo acoplamento".
- Classes de modelo nas L413–L623; views nas L2535–L2651; controller nas L2657–L2944.
- Commit `4062d0d` trouxe o arquivo já estruturado dessa forma.

## Consequências

- 🟢 Regras de negócio ficam testáveis sem DOM (em teoria): preço, mesclagem, formatação da mensagem e filtro estão nas classes/funções puras.
- 🟢 A tela é derivada do estado (`innerHTML` a partir de views), facilitando entender o fluxo; eventos de listas usam delegação.
- 🟢 Um único arquivo simplifica publicar, mas **não há módulos/imports**: qualquer alteração exige editar os dois HTMLs (raiz e fonte) sem barreira de compilação.
- 🟡 A separação é por convenção textual, não imposta pelo runtime; nada impede views/controllers acessarem estado global.
- 🟡 `script` é global e executa no carregamento; não há testes automatizados para as classes.
- 🟡 A re-renderização via `innerHTML` exige `escapeHtml` consistente; URLs de imagem de categoria/banner não são escapadas (dados estáticos controlados).
- 🟢 `MENU_DATA` é dado literal, não uma camada de persistência; o controller inicializa `catalog` e `cart` no topo do bloco (L2528–L2529).
