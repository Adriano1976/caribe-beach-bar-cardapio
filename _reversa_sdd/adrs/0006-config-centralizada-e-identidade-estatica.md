# ADR 0006 — Centralizar número de WhatsApp, valor do gin e quantidade máxima em `CONFIG`

- **Status:** Aceita (retroativa)
- **Data da decisão:** 2026-12-15 (commit `4062d0d`)
- **Decidido por:** Adriano Santos
- **Confiança:** 🟢 CONFIRMADO

## Contexto

O WhatsApp aparece no hero, no rodapé e no botão de pedido da sacolinha; o acréscimo de gin aparece no detalhe do item, nos preços unitários e na mensagem; a quantidade máxima (99) aparece na seleção e na sacolinha. O `README.md` promete "nada de strings mágicas" e que "o número do WhatsApp fica numa constante única (`CONFIG`)".

## Decisão

Criar um objeto `CONFIG` congelado (`Object.freeze`) com `whatsappUrl`, `ginExtraCents` e `maxQuantity` (L406–L410), lido pelo modelo (preço unitário, quantidade) e pelo controller (links fixos, labels e ARIA). O restante da identidade (textos, Instagram, versículo, crédito, cores, fontes) permanece **estático no HTML/CSS**.

## Evidências

- `const CONFIG = Object.freeze({ whatsappUrl: "https://wa.me/+5579998497510", ginExtraCents: 500, maxQuantity: 99 });` (L406–L410).
- `applyWhatsappLinks()` aplica `CONFIG.whatsappUrl` aos elementos `[data-whatsapp-link]` e atualiza preço/ARIA do gin (L2674–L2681).
- `MenuItem.unitPriceCents`, `OrderSelection` e `Cart` usam `CONFIG.ginExtraCents`/`maxQuantity` (L453–L456, L611–L613, L555, L566).
- `WhatsAppMessage.orderUrl` usa `CONFIG.whatsappUrl` (L590–L593).
- `README.md`: "o número do WhatsApp fica numa constante única (`CONFIG`), usada pelo topo, rodapé e sacolinha".
- Links de Instagram fixos no HTML (L265 e L297), fora de `CONFIG`; nota de Drinks com "R$ 5,00" fixo (L1374).

## Consequências

- 🟢 Trocar o número do WhatsApp requer editar um ponto por arquivo (`CONFIG`), nos dois HTMLs (ADR 0005).
- 🟢 Alterar `ginExtraCents` ou `maxQuantity` propaga-se automaticamente para preços, limites, FAB e mensagem (exceto onde houver texto fixo).
- 🟡 `applyWhatsappLinks` roda só no bootstrap; mudanças de `CONFIG` em runtime não atualizam os links já aplicados até recarregar.
- 🟢 `Object.freeze` impede mutação acidental do objeto (mas o código ainda poderia alterar os campos indiretamente? Não — o objeto está congelado).
- 🟡 A nota fixa da categoria Drinks ("R$ 5,00") e o texto do Instagram não derivam de `CONFIG`; alterações nesses valores exigem editar o HTML em vários lugares.
- 🟡 Textos de marca/localização/contato são estáticos; não há fonte de dados ou CMS. Isso é coerente com o perfil do produto, mas centraliza a edição em quem mantém o HTML.
- 🟢 O README recomenda editar somente a constante para trocar o WhatsApp; isso é verdadeiro no código, mas depende de alterar a cópia publicada (raiz) e a fonte.
