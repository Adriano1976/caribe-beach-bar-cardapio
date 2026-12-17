# Spec Impact Matrix — caribe-beach-bar-cardapio

> Gerado pelo **Arquiteto** (Reversa 1.3.7) em 2026-12-17
> Objetivo: mostrar qual componente/feature impacta quais partes do sistema; base para o Redator (specs) e para a análise de mudanças.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## 0. Como ler

- As **features** abaixo são as unidades de organização das specs (`granularity = feature`, `layout = feature-folder`), definidas no Scout e adotadas pelo usuário.
- As **specs por feature ainda serão geradas pelo Redator** em `_reversa_sdd/<feature>/`; a coluna "Spec a gerar" indica o destino previsto, não um arquivo existente.
- As linhas de código referem-se ao `index.html` raiz (em `fonte/index.html`, subtraia 10).
- Confiança mestre da matriz: 🟢 (código e artefatos existentes); 🟡 nas inferências de impacto operacional.

## 1. Features → código, regras e artefatos

| Feature | Spec a gerar | Código principal (index.html) | Regras de domínio | ADRs | Fluxograma | Entidades/estruturas | Depende de | Impacto de mudança |
|---|---|---|---|---|---|---|---|---|
| `catalogo` | `_reversa_sdd/catalogo/` | L404–L623, L627–L2526, L2531–L2606 | BR-01..BR-08, BR-41, BR-44, BR-45 | 0001, 0002, 0003, 0005 | `flowcharts/catalogo.md` | `MENU_DATA`, Category, MenuGroup, MenuItem, Variant | — | Alto (dados, preços, exibição) |
| `busca-filtros` | `_reversa_sdd/busca-filtros/` | L457–L518, L2535–L2606, L2668–L2721, L2871–L2883 | BR-09..BR-14 | 0003 | `flowcharts/busca-filtros.md` | `uiState`, `MenuCatalog.filter` | `catalogo` | Médio (descoberta de itens) |
| `detalhe-item` | `_reversa_sdd/detalhe-item/` | L597–L616, L2608–L2617, L2744–L2796, L2841–L2855, L2885–L2903 | BR-15..BR-21 | 0002, 0004, 0006 | `flowcharts/detalhe-item.md` | OrderSelection, Variant, MenuItem | `catalogo`, `sacolinha`, `acessibilidade-navegacao` | Alto (seleção e preço) |
| `sacolinha` | `_reversa_sdd/sacolinha/` | L521–L571, L2619–L2651, L2799–L2868, L2905–L2918 | BR-22..BR-28 | 0001, 0002, 0004, 0006 | `flowcharts/sacolinha.md` | Cart, CartLine | `catalogo`, `pedido-whatsapp`, `acessibilidade-navegacao` | Alto (totais, essência do pedido) |
| `pedido-whatsapp` | `_reversa_sdd/pedido-whatsapp/` | L574–L594, L2674–L2681, L2806–L2810, L2914 | BR-29..BR-35 | 0001, 0004, 0006 | `flowcharts/pedido-whatsapp.md` | WhatsAppMessage, CONFIG | `sacolinha`, `identidade-contato` | Alto (contrato com o atendimento) |
| `identidade-contato` | `_reversa_sdd/identidade-contato/` | L9–L32, L254–L302, L406–L410, L2674–L2681 | BR-36..BR-40 | 0005, 0006, 0008 | `flowcharts/identidade-contato.md` | CONFIG, HTML/CSS de marca | — | Baixo/Médio (marca e contatos) |
| `acessibilidade-navegacao` | `_reversa_sdd/acessibilidade-navegacao/` | L2724–L2741, L2920–L2937, L30–L32, L239–L251, atributos ARIA no HTML | Sem BR específica; requisitos implícitos no código | — | `flowcharts/acessibilidade-navegacao.md` | DOM, overlays, foco | `detalhe-item`, `sacolinha`, `busca-filtros` | Médio (transversal a toda a UI) |
| `empacotamento-publicacao` | `_reversa_sdd/empacotamento-publicacao/` | `index.html` raiz, `fonte/index.html`, `assets/`, `netlify.toml`, workflow, `README.md` | BR-41..BR-46 | 0001, 0005, 0007, 0008 | `flowcharts/empacotamento-publicacao.md` | Artefato base64, fonte, pipeline | Todos | Alto (release inteiro) |

## 2. Mudança em X → impacto em Y

| Mudança | Impacta diretamente | Impacta indiretamente | Artefatos a atualizar | Validação necessária | Risco | Confiança |
|---|---|---|---|---|---|---|
| Preço/nome/descrição de item | `catalogo`, `detalhe-item`, `sacolinha`, `pedido-whatsapp` | busca (nome/descrição), preços exibidos, mensagens | `MENU_DATA` nos dois HTMLs; `data-dictionary.md`; ERD; specs; artefato base64 se houver imagem | Caso de referência (R$ 169,00); somas e formatação; busca | Alto | 🟢 |
| Nova categoria/grupo | `catalogo`, `busca-filtros` | chips/contagem, seções, filtro, scroll | `MENU_DATA`; inventário/dicionário; specs | Chips, ordenação, scroll, busca | Alto | 🟢 |
| Nova variante ou mudança de `allowsGin` | `detalhe-item`, `catalogo`, `sacolinha`, `pedido-whatsapp` | preço unitário, extrato da mensagem, estoque de opções | `MENU_DATA`; `data-dictionary.md`; specs; ADR 0002 | Cenários de variante/gin; bloqueio em sem álcool; total | Alto | 🟢 |
| Nova imagem de item | `catalogo`, `detalhe-item`, `sacolinha` | `index.html` base64; tamanho do HTML; OG se for capa | `assets/`; `fonte/index.html` (src); `index.html` (data URI); docs | Referência de asset; exibição; fallback | Médio | 🟢 |
| Mudança em `CONFIG.whatsappUrl` | `identidade-contato`, `pedido-whatsapp` | links do hero/rodapé, botão da sacolinha, aria | `CONFIG` nos dois HTMLs; specs; ADR 0006 | Abrir links; URL `wa.me`; mensagem | Alto | 🟢 |
| Mudança em `CONFIG.ginExtraCents` | `detalhe-item`, `sacolinha`, `pedido-whatsapp` | preço unitário, total, texto do ui, nota fixa de Drinks | `CONFIG`; `MENU_DATA` (nota Drinks); specs; ADR 0006 | Cálculo; mensagem; nota da categoria | Médio | 🟢 |
| Mudança em `CONFIG.maxQuantity` | `detalhe-item`, `sacolinha` | botões +/−, mesclagem, label | `CONFIG`; specs | Limites e remoção | Médio | 🟢 |
| Mudança de texto de marca/contato | `identidade-contato` | OG/título, hero, rodapé, créditos | HTML (root e fonte); `og-cover` se visual; specs | Revisão textual; preview social | Baixo | 🟢 |
| Mudança de link do Instagram | `identidade-contato` | nada | HTML (2 links); specs | Revisão de links | Baixo | 🟢 |
| Mudança de tokens de cor/tipografia | `identidade-contato`, `acessibilidade-navegacao` | todas as views; tema escuro; contraste | CSS inline (root e fonte); `og-cover` se necessário | Contraste, tema, responsividade | Médio | 🟢 |
| Mudança em `MenuView`/chips | `catalogo`, `busca-filtros`, `acessibilidade-navegacao` | busca, filtros, leitores de tela | JS inline; specs; fluxogramas | Renderização, ARIA, foco | Médio | 🟢 |
| Mudança em `DetailView`/detalhe | `detalhe-item`, `sacolinha`, `acessibilidade-navegacao` | preço, adição, overlays | JS inline/HTML; specs; fluxogramas | Fluxo de seleção; foco; teclado | Alto | 🟢 |
| Mudança em `OrderSelection` (regras) | `detalhe-item` | `sacolinha`, `pedido-whatsapp` | JS inline; specs; ADR 0002; state-machines | Preço, gin, limits, total | Alto | 🟢 |
| Mudança em `Cart`/`CartLine` | `sacolinha`, `pedido-whatsapp`, `detalhe-item` | total, contagem, mesclagem, FAB, mensagem | JS inline; specs; ERD; state-machines | Mesclagem, limpar, remover, total, vazio | Alto | 🟢 |
| Mudança em `WhatsAppMessage` | `pedido-whatsapp`, `sacolinha` | contrato do atendimento; teste R$ 169 | JS inline; specs; ADR 0004 | Formato da mensagem; URL; encode; observações | Alto | 🟢 |
| Mudança em overlay/foco/ARIA | `acessibilidade-navegacao`, `detalhe-item`, `sacolinha` | busca (ARIA dos chips/contagem) | JS/CSS/HTML; specs | Teclado (`Esc`, `Tab`), foco, `inert`, ARIA | Médio | 🟢 |
| Mudança de `fonte/index.html` | Todos os módulos | sincronização com o artefato raiz | `fonte/index.html`; `index.html`; docs; testes | Diff normalizado; empacotamento; OG/favicon | Alto | 🟢 |
| Mudança de `index.html` raiz | Todos os módulos | deploy; imagens base64; OG | artefato; ver `fonte`; README/deploy | Abrir arquivo; referências base64; preview | Alto | 🟢 |
| Mudança em `assets/` | `catalogo`, `identidade-contato` | artefato base64; OG; peso | `assets/`; `fonte/index.html`; `index.html` | Referências; existência; tamanho | Médio | 🟢 |
| Mudança em `netlify.toml` | Publicação/cache/exposição | todos os acessos | config; specs; `architecture.md` | Deploy; headers; URLs | Médio | 🟢 |
| Mudança no workflow de pacotes | Entrega de mídia/fonte | repositório, histórico, permissões | workflow; ADR 0007; specs | Push em `pacotes/**`; `git add -A`; rollback | Médio | 🟢 |
| Mudança em `README.md`/`docs/` | Manutenção/documentação | operação; confusão sobre artefato | docs; specs | Consistência com código | Baixo | 🟢 |

## 3. Rastreabilidade de regras e decisões por feature

| Feature | BRs (domain.md) | ADRs | Lacunas relacionadas | Fluxograma | Análise de código |
|---|---|---|---|---|---|
| `catalogo` | BR-01..BR-08, BR-41, BR-44, BR-45 | 0001, 0002, 0003, 0005 | L-03, L-04, L-10 | `catalogo.md` | §3.1, §4 |
| `busca-filtros` | BR-09..BR-14 | 0003 | L-10 | `busca-filtros.md` | §3.2 |
| `detalhe-item` | BR-15..BR-21 | 0002, 0004, 0006 | L-09, L-07 | `detalhe-item.md` | §3.3 |
| `sacolinha` | BR-22..BR-28 | 0001, 0002, 0004, 0006 | L-01, L-08 | `sacolinha.md` | §3.4 |
| `pedido-whatsapp` | BR-29..BR-35 | 0001, 0004, 0006 | L-02, L-06 | `pedido-whatsapp.md` | §3.5 |
| `identidade-contato` | BR-36..BR-40 | 0005, 0006, 0008 | L-05, L-09 | `identidade-contato.md` | §3.6 |
| `acessibilidade-navegacao` | — (requisitos de qualidade implícitos) | — | necessidades de a11y não formalizadas | `acessibilidade-navegacao.md` | §3.7 |
| `empacotamento-publicacao` | BR-41..BR-46 | 0001, 0005, 0007, 0008 | L-03, L-04 | `empacotamento-publicacao.md` | §3.8 |

## 4. O que cada spec deve conseguir cobrir (checklist para o Redator)

- **`catalogo`:** carga de `MENU_DATA`, campos obrigatórios/opcionais, preço em centavos, preço de item vs variante, `orderPrefix`, formatação monetária, exibição de preço/descrição/foto, categorias/grupos, ids estáveis.
- **`busca-filtros`:** normalização, campos indexados, filtro por categoria, chips/contagem, estado vazio, contagem de resultados, destaque, comportamento de query vazia.
- **`detalhe-item`:** seleção inicial, variante, gin (permitido/bloqueado), quantidade 1..99, observação 200 + limpeza, preço/total, confirmação/toast, foco ao fechar.
- **`sacolinha`:** chave de mesclagem, limite de quantidade, remoção, limpar, totais, contagem, FAB, vazio, sem persistência, snapshots.
- **`pedido-whatsapp`:** formato exato da mensagem, extras, observações, total, `encodeURIComponent`, URL base, links fixos sem texto, ausência de backend, caso R$ 169,00.
- **`identidade-contato`:** textos, localização, Instagram/WhatsApp, crédito, tema, fontes, créditos, OG/favicon, ausência de horário/endereço completo.
- **`acessibilidade-navegacao`:** diálogos, foco, `Esc`, `Tab`, fundo inerte, ARIA, `prefers-reduced-motion`, tema, alvos de toque; definir critérios de aceitação e plano de teste.
- **`empacotamento-publicacao`:** artefato vs fonte, imagens base64, OG/favicon, Netlify (`publish`, cache), workflow de pacotes, processo de build (lacuna), exposição de pastas, checklist de publicação.

## 5. Prioridades de risco

| Prioridade | Risco | Impacto | Ação sugerida |
|---|---|---|---|
| P0 | Processo de geração do `index.html` base64 não versionado | Alto | Documentar/automatizar o empacotamento; incluir no checklist de release |
| P0 | README × artefato base64 inconsistentes | Alto | Corrigir instruções de atualização; apontar fonte/artefato |
| P1 | Duplicação raiz/fonte sem teste de sincronização | Alto | Definir fluxo único de edição + script de geração/diff |
| P1 | `publish = "."` pode expor pastas internas | Médio/Alto | Confirmar política; ajustar publish/redirects se necessário |
| P1 | Sem testes automatizados | Médio/Alto | Criar testes para preço, gin, mesclagem, total e mensagem |
| P1 | Fonte autoritativa do cardápio ausente | Médio/Alto | Definir planilha/fonte e conciliação com `MENU_DATA` |
| P2 | Sem persistência da sacolinha | Médio | Confirmar regra de negócio; se necessário, definir storage |
| P2 | Sem validação de dados | Médio | Validar ids/preços/estrutura na edição (script) |
| P2 | Ausência de auditoria de acessibilidade | Médio | Revisar contraste, leitores de tela, teclado |
| P2 | Tamanho do HTML (6,1 MB) | Médio | Avaliar artefato com assets externos ou empacotamento menos pesado |
| P3 | Instagram duplicado, nota fixa de gin, chave com `|`, fontes sem versão | Baixo | Limpeza/centralização gradual |

## 6. Notas

- A matriz será refinada quando o Redator gerar as specs por feature (IDs de requisitos, casos de teste e critérios de aceitação).
- Toda mudança em `MENU_DATA`, `CONFIG`, CSS/HTML ou no artefato publicado deve ser refletida nos dois HTMLs enquanto o processo de build não existir (ADR 0005).
- As decisões validadas (Q1–Q13) estão em `questions.md`; pendências residuais em `gaps.md`.

## 7. Atualizações pós-validação (Q1–Q13, Revisor 2026-12-17)

As decisões do usuário ajustam o alvo de reimplementação (ver `questions.md` e specs das units):

- 🟢 **Q1:** build reproduzível da raiz a partir da fonte (mantém P0 para reimplementação; processo atual é externo/IA-Muse).
- 🟢 **Q2:** fonte autoritativa = transcrição do cardápio físico; manutenção manual pelo desenvolvedor; preços pendentes de conferência item a item (risco residual).
- 🟢 **Q3:** fluxo `pacotes/` foi uso único; documentar como carga eventual ou remover (impacto no CI/documentação).
- 🟢 **Q4:** publicar apenas o cardápio; restringir a saída/bloquear pastas de manutenção (implementar no deploy).
- 🟢 **Q5:** sacolinha passa a persistir em `localStorage` com expiração curta e limpeza após envio (impacto no modelo/estado e nos testes).
- 🟢 **Q6/Q7:** observação livre apenas; escopo restrito a cardápio + WhatsApp (sem pagamento/entrega/status/estoque/backend).
- 🟢 **Q8/Q9:** gin desabilitado com dica; contato atual mantido sem horário/telefone/endereço completo (corrigir README; aguardar confirmação oficial).
- 🟢 **Q10:** busca passa a indexar labels de variante/grupo (impacto em `busca-filtros` e no catálogo).
- 🟢 **Q11:** meta WCAG 2.1 AA e navegadores dos últimos 2 anos; degradação sem quebrar o pedido.
- 🟢 **Q12:** formato da mensagem é contrato vigente, a validar com o restaurante na entrega e versionar mudanças.
- 🟢 **Q13:** validação de dados em build/teste e ids explícitos/estáveis para grupos e variantes.

Pendências residuais: preços a conferir item a item (Q2), validação formal do formato com o restaurante (Q12), confirmação oficial de endereço/horários (Q9), testes automatizados (todas as units).
