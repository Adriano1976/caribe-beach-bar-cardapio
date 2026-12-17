# Acessibilidade e Navegação, Tarefas de Implementação

> Unit `acessibilidade-navegacao` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Origem: `index.html` (em `fonte/index.html`, subtraia 10). Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Pré-requisitos

- [ ] 🟢 HTML dos diálogos `#detail`/`#cart`, FAB, toast, contagem e controles definido.
- [ ] 🟢 Units `detalhe-item` e `sacolinha` com funções de abrir/fechar/render.
- [ ] 🟢 CSS global de foco/tema/movimento.
- [ ] 🟢 Nenhum banco/schema; nenhuma variável de ambiente.

## Tarefas

- [ ] **T-01**, Adicionar semântica ARIA no HTML: `role="dialog"`, `aria-modal`, `aria-labelledby` nos diálogos; `aria-label` em botões; `aria-pressed` em chips; `role="status"`/`aria-live` na contagem e no toast; `<output aria-live="polite">` para quantidade; `role="radiogroup"` nas variantes.
  - Origem no legado: `index.html:279,309,327,341,361,390`
  - Critério de pronto: atributos presentes e coerentes com os textos; rótulos acessíveis.
  - Confiança: 🟢

- [ ] **T-02**, Implementar `setBackgroundInert`, `openOverlay` e `closeOverlay` (mostrar/ocultar overlay, bloquear scroll via `body.detail-open`, inativar/liberar o fundo, animação com rAF).
  - Origem no legado: `index.html:2724-2741,134`
  - Critério de pronto: fundo inerte (quando suportado), body sem scroll, classes/hidden corretos; liberação ao fechar.
  - Confiança: 🟢

- [ ] **T-03**, Implementar a gestão de foco: foco inicial no botão Voltar, `Esc` fecha o overlay ativo (detalhe primeiro), `Tab`/`Shift+Tab` circulam os focáveis visíveis, retorno ao item de origem/FAB.
  - Origem no legado: `index.html:2788,2793,2827,2920-2937`
  - Critério de pronto: foco preso no diálogo; não escapa para o fundo; retorno correto; sem erro quando o elemento de origem sumiu.
  - Confiança: 🟢

- [ ] **T-04**, Implementar a restauração de foco após ações de linha da sacolinha (mesmo botão, fallback "−"/Voltar) e após "Limpar".
  - Origem no legado: `index.html:2863-2867,2911`
  - Critério de pronto: foco permanece previsível após plus/minus/remove/limpar.
  - Confiança: 🟢

- [ ] **T-05**, Implementar estilos de foco visível (`:focus-visible`) em chips, itens, botões de voltar, variantes, controles e links.
  - Origem no legado: CSS `index.html:97,141,197,206` (entre outros)
  - Critério de pronto: contorno visível em navegação por teclado sem afetar o layout.
  - Confiança: 🟢

- [ ] **T-06**, Implementar tema automático claro/escuro via `prefers-color-scheme` e declarar `color-scheme`.
  - Origem no legado: `index.html:6,30-32`
  - Critério de pronto: com preferência escura, as variáveis escuras são aplicadas e o texto permanece legível.
  - Confiança: 🟢

- [ ] **T-07**, Implementar `prefers-reduced-motion`: desligar animações, transições e scroll suave.
  - Origem no legado: `index.html:239,251`
  - Critério de pronto: nenhuma transição/animação ativa sob a preferência; scroll deixa de ser suave.
  - Confiança: 🟢

- [ ] **T-08**, Definir alvos de toque/alturas mínimas para botões e controles relevantes.
  - Origem no legado: CSS `index.html:39,129,194,204` (entre outros)
  - Critério de pronto: botões principais/controles de quantidade atendem às alturas mínimas definidas.
  - Confiança: 🟢

- [ ] **T-09**, Integrar anúncios/estados (`live regions`) com a busca, o toast e a quantidade, garantindo atualização de texto.
  - Origem no legado: `index.html:279,341,390,2692-2705,2829-2840`
  - Critério de pronto: contagem/toast/quantidade são atualizados nos elementos com live region.
  - Confiança: 🟢

- [ ] **T-10**, Manter as boas práticas atuais como critério e perseguir WCAG 2.1 AA como meta de qualidade; auditoria formal não obrigatória nesta fase (Q11).
  - Origem no legado: boas práticas implementadas; sem auditoria formal
  - Critério de pronto: checklist de boas práticas mantido; auditoria formal registrada como recomendação, não bloqueio.
  - Confiança: 🟢 (decisão) / 🟡 (verificação não formal)

- [ ] **T-11**, Verificar degradação em navegadores modernos dos últimos 2 anos sem `inert`/`:has`/`color-mix`/`svh`, garantindo que consulta e pedido continuam funcionando (Q11).
  - Origem no legado: uso condicional de `inert`; CSS moderno sem fallback
  - Critério de pronto: fluxo de pedido funcional nos navegadores-alvo.
  - Confiança: 🟢/🟡

## Tarefas de Teste

- [ ] **TT-01**, Teste de teclado: abrir detalhe, percorrer controles, Tab circular, Esc fechar, foco retornar.
- [ ] **TT-02**, Teste de foco na sacolinha: abrir pelo FAB, ações de linha, limpar, fechar e retorno ao FAB.
- [ ] **TT-03**, Teste de fundo inerte/scroll bloqueado com overlay aberto.
- [ ] **TT-04**, Teste de ARIA: atributos, nomes acessíveis, `aria-pressed`, `role="status"`/`aria-live`.
- [ ] **TT-05**, Teste de tema escuro por preferência do SO.
- [ ] **TT-06**, Teste de `prefers-reduced-motion` (sem animações/transições/scroll suave).
- [ ] **TT-07**, Teste de alvos de toque/alturas mínimas e foco visível.
- [ ] **TT-08**, Teste com leitor de tela (NVDA/VoiceOver) — pendente.

- [ ] **TT-09**, Testar degradação sem recursos modernos (Q11).

## Tarefas de Migração de Dados

- 🟢 Não aplicável: sem banco/migração.

## Ordem Sugerida

1. T-01 (semântica) e T-02/T-03 (overlays/foco).
2. T-04 e T-09 (foco pós-ação e anúncios).
3. T-05, T-06, T-07 e T-08 (CSS/preferências/alvos).
4. T-10 e TT-01..TT-08 (auditoria e testes).

## Lacunas Pendentes (🔴)

- 🟡 Auditoria formal WCAG não é obrigatória nesta fase (Q11); testes com leitor de tela são recomendados.
- 🟢 **Q11:** navegadores-alvo modernos dos últimos 2 anos; recursos modernos devem degradar sem quebrar o pedido.
- 🟢 **Q11:** meta WCAG 2.1 AA definida pelo usuário (sem auditoria formal obrigatória nesta fase).
- 🟡 Dependência de 41 ids do DOM; ausência de um elemento quebra o bootstrap.
