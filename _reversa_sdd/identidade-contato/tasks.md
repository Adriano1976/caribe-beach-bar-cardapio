# Identidade e Contato, Tarefas de Implementação

> Unit `identidade-contato` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Origem: `index.html` (em `fonte/index.html`, subtraia 10). Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Pré-requisitos

- [ ] 🟢 `CONFIG` definido (pode ser criado nesta unit ou na de `pedido-whatsapp`).
- [ ] 🟢 Assets de marca (`favicon`, hero, `og-cover.jpg`) disponíveis.
- [ ] 🟢 `Money.format` disponível.
- [ ] 🟢 Nenhum banco/schema; nenhuma variável de ambiente.
- [x] 🟢 Decisão Q9: não exibir horário/telefone fixo/endereço completo por enquanto; incluir somente após confirmação oficial do restaurante.

## Tarefas

- [ ] **T-01**, Definir `<head>`: `lang="pt-BR"`, viewport, `color-scheme`, título, descrição, favicon e links de Google Fonts (Baloo 2, Nunito Sans).
  - Origem no legado: `index.html:1-23`
  - Critério de pronto: metadados presentes; fontes carregadas com fallback no CSS; idioma declarado.
  - Confiança: 🟢

- [ ] **T-02**, Definir tokens CSS no `:root` e variantes escuras em `prefers-color-scheme: dark`; definir fontes com fallback.
  - Origem no legado: `index.html:24-32` (e CSS L35–L49)
  - Critério de pronto: paleta clara/escura aplicada; texto legível; famílias `Baloo 2`/`Nunito Sans` com fallback.
  - Confiança: 🟢

- [ ] **T-03**, Implementar o hero (badge, título, slogan, subtítulo, CTAs) com os textos de `design.md`.
  - Origem no legado: `index.html:256-269`
  - Critério de pronto: textos e CTAs exibidos; Instagram em `https://www.instagram.com/caribeachbar`; WhatsApp com `data-whatsapp-link`.
  - Confiança: 🟢

- [ ] **T-04**, Implementar o rodapé (nome, localização, links, versículo, crédito).
  - Origem no legado: `index.html:291-302`
  - Critério de pronto: textos exatos; dois links de contato; aviso de preços/fotos ilustrativas.
  - Confiança: 🟢

- [ ] **T-05**, Implementar `CONFIG` congelado e `applyWhatsappLinks()` (links fixos + preço/ARIA do gin).
  - Origem no legado: `index.html:406-410,2674-2681`
  - Critério de pronto: href dos links = `CONFIG.whatsappUrl`; `#ginPrice` = `+ R$ <ginExtraCents>`; aria-label correspondente.
  - Confiança: 🟢

- [ ] **T-06**, Chamar `applyWhatsappLinks()` no bootstrap, antes dos renders.
  - Origem no legado: `index.html:2940`
  - Critério de pronto: ao carregar, links e textos de gin já estão aplicados.
  - Confiança: 🟢

- [ ] **T-07**, Incluir metadados Open Graph/Twitter e favicon embutido no artefato publicado (raiz), preservando a versão de fonte sem OG.
  - Origem no legado: `index.html:7-20`; `fonte/index.html:7-8`
  - Critério de pronto: `og:title/description/image/url` e `twitter:card` na raiz; favicon no fonte aponta para `assets/favicon.png`.
  - Confiança: 🟢

- [ ] **T-08**, Manter a ausência de horário/telefone fixo/endereço completo (Q9); aguardar confirmação do restaurante e, quando confirmado, incluir no rodapé/metadados; centralizar o Instagram em `CONFIG` se aprovado.
  - Origem no legado: ausência no HTML (L-05); Instagram duplicado em L265/L297
  - Critério de pronto: página mantém apenas os dados confirmados; a pendência de confirmação oficial fica registrada.
  - Confiança: 🟢 (decisão) / 🔴 (pendente dado oficial do restaurante)

## Tarefas de Teste

- [ ] **TT-01**, Teste de conteúdo do hero/rodapé (textos, links, versículo, crédito).
- [ ] **TT-02**, Teste de `applyWhatsappLinks`: links fixos com URL correta e sem `text`.
- [ ] **TT-03**, Teste de `CONFIG.ginExtraCents` refletido em `#ginPrice` e ARIA.
- [ ] **TT-04**, Teste de tema claro/escuro via preferência do SO.
- [ ] **TT-05**, Teste de metadados OG (artefato raiz) e favicon (raiz/fonte).
- [ ] **TT-06**, Teste de ausência de horário/telefone/endereço/biografia (conforme decisão atual).
- [ ] **TT-07**, Teste de fallback de fonte (desabilitar Google Fonts).

## Tarefas de Migração de Dados

- 🟢 Não aplicável: sem banco/migração.

## Ordem Sugerida

1. T-01 e T-02 (base visual/idioma).
2. T-03 e T-04 (conteúdo e links).
3. T-05 e T-06 (CONFIG e bootstrap).
4. T-07, T-08 e TT-01..TT-07 (metadados, decisão e testes).

## Lacunas Pendentes (🔴)

- 🟢 **Q9:** não exibir por enquanto; pendente apenas a confirmação oficial do restaurante sobre endereço/horários.
- 🟢 **BR-46:** nota fixa do gin na categoria Drinks (R$ 5,00) não deriva de `CONFIG`.
- 🟢 Instagram duplicado; mudança exige editar dois links (e dois artefatos).
- 🟡 Open Graph com domínio/capa fixos; cache social pode exigir novo `?v=`.
- 🟡 Sem auditoria de acessibilidade/contraste.
