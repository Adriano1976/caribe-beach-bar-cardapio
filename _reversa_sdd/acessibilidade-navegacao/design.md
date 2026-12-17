# Acessibilidade e Navegação, Design Técnico

> Unit `acessibilidade-navegacao` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `code-analysis.md`, `flowcharts/acessibilidade-navegacao.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Interface

| Símbolo | Assinatura | Retorno | Observação | Confiança |
|---|---|---|---|---|
| `setBackgroundInert` | `(on: boolean)` | `void` | Aplica `inert` em `header.hero, .toolbar, main, #empty, footer, .fab` se suportado | 🟢 L2724 |
| `openOverlay` | `(el: HTMLElement, focusEl: HTMLElement)` | `void` | `hidden=false`, scrollTop 0, `body.detail-open`, fundo inerte, rAF `.open`, `focusEl.focus()` | 🟢 L2728 |
| `closeOverlay` | `(el: HTMLElement)` | `void` | remove `.open`, `hidden=true`, remove `body.detail-open`, libera `inert` | 🟢 L2736 |
| `openDetail` / `closeDetail` | `(itemId, trigger)` / `()` | `void` | Foco inicial no Voltar; retorno ao trigger; zera seleção | 🟢 L2780 / L2790 |
| `openCart` / `closeCart` | `()` / `()` | `void` | Retorno do foco ao FAB se visível | 🟢 L2819 / L2823 |
| Listener de `keydown` | `(event: KeyboardEvent)` | `void` | `Esc` fecha o overlay ativo; `Tab` prende o foco | 🟢 L2920 |
| `showToast` | `(message: string)` | `void` | `role="status"`/`aria-live`; 2600 ms | 🟢 L2829 |
| CSS `prefers-color-scheme` | media query | — | Tema escuro automático | 🟢 L30–L32 |
| CSS `prefers-reduced-motion` | media query | — | Desliga animações/transições/scroll suave | 🟢 L239, L251 |

## Fluxo Principal

1. 🟢 `openOverlay(el, focusEl)` é chamado por `openDetail` (com `#detailBack`) ou `openCart` (com `#cartBack`) (L2788, L2821).
2. 🟢 O overlay é tornado visível (`el.hidden = false`), o scroll interno zera, `body` ganha `detail-open` (bloqueio de scroll) e o fundo é marcado como inerte (L2728–L2732).
3. 🟢 No próximo frame, a classe `.open` dispara a animação de entrada; `focusEl.focus()` coloca o foco no botão Voltar (L2733–L2734).
4. 🟢 O fundo é isolado por `setBackgroundInert(true)`: para cada elemento de fundo, se `"inert" in el`, define `inert = true` (L2724–L2727).
5. 🟢 Com um overlay aberto, o listener global de `keydown`:
   - em `Escape`: identifica o overlay aberto (`#detail` se visível, senão `#cart`), chama `closeDetail` ou `closeCart` e cancela o evento (L2920–L2927);
   - em `Tab`: coleta os focáveis do overlay (botões/links/inputs/textareas não desabilitados, excluindo radios não marcados e elementos sem layout) e envolve o primeiro/último (L2928–L2936).
6. 🟢 Ao fechar, `closeOverlay` remove `.open`, volta `hidden=true`, remove `body.detail-open` e libera o `inert` (L2736–L2741); os wrappers restauram o foco (trigger/FAB) (L2793, L2827).

## Fluxos Alternativos

- 🟢 **Navegador sem `inert`:** `setBackgroundInert` não aplica nada; a prisão de foco por `Tab` continua ativa, mas o fundo não é tecnicamente inerte (L2726).
- 🟢 **Foco no primeiro/último:** `Shift+Tab` no primeiro vai ao último; `Tab` no último vai ao primeiro (L2935–L2936).
- 🟢 **Foco de origem removido:** `closeDetail` só foca `detailTrigger` se `document.contains(detailTrigger)` (L2793).
- 🟢 **Sacolinha vazia ao fechar:** `closeCart` só foca o FAB se ele não estiver oculto (L2826–L2827).
- 🟢 **Ação em linha da sacolinha:** após renderizar, tenta focar o mesmo botão de ação; se não existir, foca "−" ou Voltar (L2863–L2867).
- 🟢 **Foco no detalhe (abertura):** o botão Voltar recebe foco; a linha de observação/quantidade permanece acessível por Tab.
- 🟢 **Toast:** `#toast` (role=status, aria-live=polite) é exibido com animação e ocultado após 2600 ms; um novo toast reinicia o timer (L2829–L2840).
- 🟡 **Overlays simultâneos:** a UI normal impede (fundo inerte), mas o código não bloqueia dois `openOverlay` programáticos.

## Dependências

- 🟢 HTML semântico/ARIA de `#detail` (L309–L359), `#cart` (L361–L388), `#toast` (L390), `#resultCount` (L279), `#qtyValue` (L341), chips e itens.
- 🟢 `openDetail`/`closeDetail` (unit `detalhe-item`) e `openCart`/`closeCart` (unit `sacolinha`).
- 🟢 `document`/DOM, `requestAnimationFrame`, `KeyboardEvent`, `inert` (nativo).
- 🟢 CSS de foco/tema/movimento/alvos (L30–L32, L97, L141, L197, L239, L251).
- 🟢 Nenhuma integração externa.

## Decisões de Design Identificadas

| Decisão | Evidência no código | Confiança |
|---|---|---|
| Overlays como diálogos modais com `hidden` e classe `.open` | L309, L361, L2728–L2741 | 🟢 |
| Fundo inerte condicional (`inert` se suportado) | L2724–L2727 | 🟢 |
| Foco inicial no Voltar; retorno ao elemento de origem/FAB | L2734, L2788, L2793, L2827 | 🟢 |
| Armadilha de foco implementada com `Tab`/`Shift+Tab` | L2928–L2936 | 🟢 |
| `Esc` com prioridade para o detalhe | L2921–L2926 | 🟢 |
| Bloqueio de scroll via classe no `body` | L134, L2731, L2739 | 🟢 |
| ARIA/live regions no HTML | L279, L341, L390, L309, L361, L2550–L2558 | 🟢 |
| Tema e movimento seguem preferências do SO, sem toggle | L30–L32, L251 | 🟢 |
| Sem persistência de preferência/estado de abertura | L2920–L2937; ausência de storage/histórico | 🟢 |

## Estado Interno

- 🟢 Não há estado próprio de aplicação; o estado vive no DOM: `hidden`, classes `open`/`detail-open`, atributos `inert`, `aria-pressed`, `activeElement`.
- 🟢 `toastTimer` (global do controller) agenda o fechamento do toast.
- 🟢 O overlay ativo é inferido por `!els.detail.hidden` / `!els.cart.hidden` no listener de teclado.
- 🟢 O histórico/URL do navegador não é alterado; não há deep link de item/overlay.

## Observabilidade

- 🟢 Nenhum log/métrica/trace de foco/teclado/abertura de overlay.
- 🟢 Nenhum relatório de violações de acessibilidade no repositório.

### Meta de qualidade e compatibilidade (Q11)

- 🟢 Meta WCAG 2.1 AA como critério de qualidade; auditoria formal não obrigatória nesta fase.
- 🟢 Navegadores-alvo: modernos dos últimos 2 anos (Chrome/Android e Safari/iOS recentes).
- 🟢 `inert`, `:has`, `color-mix` e `svh` devem degradar sem quebrar o pedido; a armadilha de foco por `Tab` continua como fallback principal.
- 🟡 Sem auditoria formal/leitor de tela registrada; recomendado testar antes de release.

## Riscos e Lacunas

- 🟢 **Q11:** meta WCAG 2.1 AA e navegadores modernos dos últimos 2 anos; auditoria formal não obrigatória nesta fase; manter boas práticas e testar degradação de `inert`/CSS moderno.
- 🟡 `inert` sem fallback para navegadores antigos; CSS moderno sem fallback.
- 🟡 Sem `aria-expanded` em eventuais controles (não existem disclosure controls); sem gestão de foco para anúncios além de live regions.
- 🟡 A armadilha de foco depende de `els.detail`/`els.cart` e assume os focáveis nativos; custom widgets adicionais exigiriam revisão.
- 🟡 O código não impõe contraste/alvos de toque mínimos globalmente; alguns botões têm `min-height`; auditoria necessária.
- 🟢 Sem persistência de tema; sem atalhos de teclado além dos nativos e `Esc`/`Tab`.
- 🟡 A ausência de um dos 41 ids quebra o bootstrap (dependência compartilhada).
