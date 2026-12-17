# Acessibilidade e Navegação

> Unit `acessibilidade-navegacao` · **Redator** (Reversa 1.3.7) · 2026-12-17
> Fontes: `index.html` (em `fonte/index.html`, subtraia 10), `code-analysis.md`, `permissions.md`, `flowcharts/acessibilidade-navegacao.md`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Visão Geral

🟢 Unidade transversal que garante o uso do cardápio por teclado, leitores de tela e diferentes preferências do sistema: diálogos modais de detalhe e sacolinha, gestão de foco, fundo inerte, bloqueio de scroll, teclado (`Esc`, `Tab`), atributos ARIA, tema claro/escuro automático, redução de movimento e alvos de toque. Não há requisitos formais de acessibilidade no legado (nenhum documento WCAG), apenas implementação observada no código.

## Responsabilidades

- 🟢 Expor os overlays como diálogos modais rotulados (`role="dialog"`, `aria-modal`, `aria-labelledby`).
- 🟢 Gerenciar foco ao abrir/fechar overlays (entrada, prisão, retorno) e fundo inerte.
- 🟢 Oferecer operação por teclado (`Esc`, `Tab`, controles nativos).
- 🟢 Expor estados e mensagens via ARIA (`aria-pressed`, `aria-live`, `role="status"`, rótulos).
- 🟢 Respeitar preferências do sistema (tema, movimento) e alvos de toque.

## Regras de Negócio

🟢 Não há BR de negócio específica; as regras abaixo são **regras de qualidade/acessibilidade** derivadas do código:

- 🟢 A tela aberta vira diálogo modal; o atributo `hidden` controla visibilidade.
- 🟢 O foco vai ao botão Voltar ao abrir; ao fechar o detalhe volta ao item de origem; ao fechar a sacolinha volta ao FAB se visível.
- 🟢 O fundo recebe `inert` (quando suportado) enquanto o overlay está aberto; `Esc` fecha; `Tab`/`Shift+Tab` circulam dentro do overlay.
- 🟢 O scroll do fundo é bloqueado (`body.detail-open { overflow: hidden }`).
- 🟢 Resultado da busca e toast usam `role="status"`/`aria-live="polite"`; quantidade selecionada usa `<output aria-live="polite">`; botões têm `aria-label`.
- 🟢 Chips usam `aria-pressed`; variantes usam `role="radiogroup"` com rótulo.
- 🟢 `prefers-color-scheme` alterna tema; `prefers-reduced-motion` desliga animações, transições e scroll suave.
- 🟢 Controles de quantidade/remover e botões de navegação têm alturas mínimas (alvos de toque); foco visível em vários componentes.
- 🟢 Foco após ações de linha tenta permanecer no mesmo botão; fallback para "−" ou Voltar.
- 🟢 **Q11 (2026-12-17):** não há requisito formal WCAG contratado; adotar WCAG 2.1 AA como meta de qualidade, manter as boas práticas atuais, sem auditoria formal obrigatória nesta fase; suportar navegadores modernos dos últimos 2 anos (Chrome/Android e Safari/iOS recentes) e degradar sem quebrar o pedido.
- 🟡 O código não impõe alvos WCAG (contraste, tamanho mínimo global, textos alternativos de todas as imagens).

## Requisitos Funcionais

| ID | Requisito | Prioridade | Confiança | Critério de Aceite |
|---|---|---|---|---|
| RF-01 | Expor `#detail` e `#cart` como diálogos modais com `role="dialog"`, `aria-modal="true"` e `aria-labelledby` apontando para o título. | Must | 🟢 | Atributos presentes; nomes acessíveis "nome do item" e "Seu pedido". |
| RF-02 | Ao abrir um overlay, mover o foco para o botão Voltar/Continuar escolhendo; ao fechar, devolver o foco à origem (item ou FAB). | Must | 🟢 | Foco correto ao abrir/fechar; se o item de origem sumiu, não foca elemento inválido. |
| RF-03 | Prender o foco no overlay (`Tab`/`Shift+Tab` circulam) e fechar com `Esc` (detalhe tem prioridade). | Must | 🟢 | Tab não escapa para o fundo; Esc fecha o overlay ativo. |
| RF-04 | Tornar o fundo inerte (`inert`) e bloquear o scroll enquanto o overlay está aberto. | Should | 🟢 | Fundo não recebe foco; página não rola; libera ao fechar. |
| RF-05 | Expor rótulos/estados: chips com `aria-pressed`, contagem com `role="status"`, toast com `role="status"`/`aria-live`, quantidade com `<output aria-live="polite">`, botões com `aria-label`. | Must | 🟢 | Injeta atributos e atualiza textos; leitores de tela recebem o estado. |
| RF-06 | Permitir operação completa por teclado (chips, itens, variantes, gin, quantidade, adicionar, sacolinha, remover/limpar, links). | Must | 🟢 | Fluxo do cardápio ao pedido executável sem mouse (exceto envio no app externo). |
| RF-07 | Exibir foco visível (`:focus-visible`) em controles interativos. | Should | 🟢 | Contorno visível em chips/itens/voltar/variantes/controles. |
| RF-08 | Aplicar tema escuro automaticamente por preferência do sistema (`prefers-color-scheme`). | Should | 🟢 | Variáveis escuras ativas quando o SO está em modo escuro. |
| RF-09 | Desligar animações, transições e scroll suave quando `prefers-reduced-motion: reduce`. | Should | 🟢 | Nenhuma transição/scroll suave ativa sob a preferência. |
| RF-10 | Manter alvos de toque com alturas mínimas (ex.: botões 40–58px; chips/itens com padding). | Should | 🟢 | Botões principais/controles de quantidade respeitam altura mínima definida no CSS. |
| RF-11 | Após ações de linha (plus/minus/remove/limpar), reposicionar o foco de forma previsível. | Should | 🟢 | Mesmo botão se disponível; senão "−" ou Voltar. |
| RF-12 | Manter títulos/landmarks semânticos (header, nav, main, footer; dialog; footer/hero). | Should | 🟢 | Registros/landmarks presentes (header.hero, nav.chips, main, footer). |
| RF-13 | Declarar idioma da página (`lang="pt-BR"`) e `viewport`/`color-scheme`. | Must | 🟢 | Atributos presentes no HTML. |

| RF-14 | Degradar sem quebrar o pedido quando recursos como `inert`, `:has`, `color-mix` e `svh` não estiverem disponíveis. | Must | 🟢 (Q11) | Em navegador moderno sem esses recursos, consulta/adicionar/pedido continuam funcionando. |
| RF-15 | Perseguir WCAG 2.1 AA como meta de qualidade, mantendo as boas práticas atuais; auditoria formal não obrigatória nesta fase. | Should | 🟢 (Q11) | Checklist de boas práticas; auditoria formal não contratada. |

## Requisitos Não Funcionais

| Tipo | Requisito inferido | Evidência no código | Confiança |
|---|---|---|---|
| Acessibilidade | Diálogos, foco, teclado, ARIA, reduced-motion e tema automático. | `index.html` L30–L32, L251, L309, L361, L2724–L2741, L2920–L2937 | 🟢 |
| Compatibilidade | `inert` é aplicado apenas se suportado (`"inert" in el`); CSS `:has`/`color-mix` não tem fallback. | L2726; CSS L62, L162–L189 | 🟢 |
| Desempenho | Aplicação de `inert` percorre 6 seletores a cada abertura/fechamento; trivial. | L2724–L2727 | 🟢 |
| Segurança | Sem impacto de segurança; sem dados sensíveis em ARIA. | L309–L359, L361–L388 | 🟢 |
| Qualidade | Sem auditoria formal nem testes com leitores de tela. | Ausência de testes/relatórios no repositório | 🟡 |
| Acessibilidade | Meta WCAG 2.1 AA; boas práticas atuais mantidas; auditoria formal não obrigatória nesta fase (Q11). | decisão do usuário (2026-12-17) | 🟢 |
| Compatibilidade | Navegadores modernos dos últimos 2 anos; `inert`, `:has`, `color-mix` e `svh` devem degradar sem quebrar o pedido (Q11). | decisão do usuário (2026-12-17) | 🟢 |

## Critérios de Aceitação

```gherkin
🟢 Cenário: abrir o detalhe com teclado
Dado o cardápio em foco
Quando o cliente aciona um item
Então o diálogo abre e o foco vai para o botão Voltar

🟢 Cenário: fechar o detalhe
Dado o diálogo de detalhe aberto
Quando o cliente pressiona Esc
Então o diálogo fecha e o foco retorna ao item que o abriu

🟢 Cenário: prisão de foco no overlay
Dado o detalhe aberto
Quando o cliente pressiona Tab repetidamente
Então o foco circula entre os controles do detalhe e não alcança o fundo

🟢 Cenário: fundo inerte
Dado o overlay aberto em navegador que suporta inert
Quando o cliente tenta focar/ativar um elemento do cardápio ao fundo
Então o elemento não está acessível (inert)

🟢 Cenário: abrir/fechar a sacolinha pelo FAB
Dado um item na sacolinha
Quando o cliente aciona o FAB e depois fecha a sacolinha
Então o foco entra no diálogo e retorna ao FAB

🟢 Cenário: estados anunciados
Dado uma busca com resultados
Quando o cliente digita
Então a contagem (role=status) é atualizada e anunciada
E os chips refletem aria-pressed

🟢 Cenário: toast acessível
Dado um item adicionado
Quando o toast aparece
Então ele tem role="status"/aria-live e informa a quantidade e o nome

🟢 Cenário: redução de movimento
Dado o sistema com prefers-reduced-motion: reduce
Quando a página é exibida
Então animações, transições e scroll suave são desligados

🟡 Cenário: leitor de tela
Dado um leitor de tela (NVDA/VoiceOver)
Quando o cliente percorre o fluxo básico
Então rótulos e estados são compreensíveis — não há evidência de teste no legado
🟢 Cenário: degradação sem recursos modernos (Q11)
Dado um navegador moderno sem suporte a inert/:has/color-mix/svh
Quando o cliente consulta o cardápio e monta o pedido
Então o fluxo continua funcional e o pedido pode ser enviado
```

## Prioridade (MoSCoW)

| Requisito | MoSCoW | Justificativa |
|---|---|---|
| Diálogos modais rotulados | Must | Base da navegação por teclado/leitor |
| Foco entra/sai e fica preso | Must | Evita perda de contexto |
| Esc/Tab e operação por teclado | Must | Acesso completo sem mouse |
| ARIA de estados/mensagens | Must | Informação essencial |
| Fundo inerte e bloqueio de scroll | Should | Evita interação externa |
| Foco visível, alvos de toque | Should | Usabilidade |
| Tema automático e reduced-motion | Should | Preferências do sistema |
| Auditoria WCAG formal | Should (meta Q11; não obrigatória nesta fase) | Qualidade desejada, sem contratação formal nesta fase |
| Degradação sem recursos modernos (Q11) | Must | Preservar o fluxo do pedido em navegadores suportados |

## Rastreabilidade de Código

| Arquivo | Elemento | Cobertura |
|---|---|---|
| `index.html` | Atributos ARIA no HTML (L256–L390) | 🟢 |
| `index.html` | `setBackgroundInert`, `openOverlay`, `closeOverlay` (L2724–L2741) | 🟢 |
| `index.html` | `openDetail`/`closeDetail`, `openCart`/`closeCart` (L2780–L2828) | 🟢 |
| `index.html` | Listener `keydown` (L2920–L2937) | 🟢 |
| `index.html` | `showToast` (L2829–L2840) | 🟢 |
| `index.html` | CSS de foco, tema, reduced-motion e alvos (L30–L32, L97, L141, L197, L239, L251) | 🟢 |
| `fonte/index.html` | cópia equivalente | 🟢 |

## Lacunas Relacionadas

- 🟢 **Q11:** meta WCAG 2.1 AA como qualidade; auditoria formal não obrigatória nesta fase; testes com leitor de tela recomendados, não bloqueantes.
- 🟡 Uso de `inert` sem fallback de foco para navegadores sem suporte (o atributo é apenas não aplicado).
- 🟡 CSS moderno sem fallback (`:has`, `color-mix`, `svh`).
- 🟢 **Q11:** requisito de qualidade definido pelo usuário (WCAG 2.1 AA como meta; sem auditoria formal obrigatória).
- 🟡 Foco/ARIA dependem de ids fixos do DOM; ausência de um elemento quebra o bootstrap.
- 🟢 Sem persistência de preferência de tema (segue o SO).
