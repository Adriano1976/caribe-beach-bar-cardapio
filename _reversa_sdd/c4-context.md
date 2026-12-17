# C4 — Nível 1: Contexto

> Gerado pelo **Arquiteto** (Reversa 1.3.7) em 2026-12-17
> Nota de renderização: o diagrama C4 é representado em `flowchart` Mermaid (mais compatível com os visualizadores) mantendo a semântica de contexto. Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA

## Diagrama

```mermaid
flowchart LR
    cliente["👤 Cliente do quiosque<br/>Person<br/>Visitante anônimo no celular"]
    mantenedor["👤 Mantenedor do cardápio<br/>Person<br/>Edita o HTML e publica"]
    sistema["Cardápio Online<br/>Caribe Beach Bar<br/>Software System<br/>SPA estática em HTML/CSS/JS"]
    whatsapp["WhatsApp<br/>External System<br/>App/site do cliente e atendimento"]
    instagram["Instagram<br/>External System<br/>Perfil @caribeachbar"]
    fonts["Google Fonts<br/>External System<br/>Baloo 2 e Nunito Sans"]
    github["GitHub + Actions<br/>External System<br/>Repositório e workflow"]
    netlify["Netlify<br/>External System<br/>Hospedagem estática / CDN"]

    cliente -->|"Consulta cardápio, busca, vê detalhe e monta sacolinha<br/>HTTPS via navegador"| sistema
    sistema -->|"Abre deep link wa.me com a mensagem do pedido<br/>URL com text"| whatsapp
    cliente -->|"Envia a mensagem no WhatsApp<br/>App ou site"| whatsapp
    sistema -->|"Carrega as folhas de estilo das fontes<br/>HTTPS"| fonts
    cliente -->|"Abre o perfil ao clicar no link<br/>HTTPS"| instagram
    mantenedor -->|"Edita e faz push na branch main<br/>Git"| github
    github -->|"Publica via integração<br/>Deploy da branch main"| netlify
    netlify -->|"Serve o artefato publicado<br/>HTTPS"| sistema
```

## Elementos do contexto

| Elemento | Tipo | Descrição | Confiança |
|---|---|---|---|
| **Cliente do quiosque** | Person | Cliente final, anônimo, acessa o cardápio pelo celular; não cria conta. | 🟢 |
| **Mantenedor do cardápio** | Person | Pessoa com acesso ao repositório que edita `MENU_DATA`/HTML e publica. | 🟢 |
| **Cardápio Online Caribe Beach Bar** | Software System | Página única estática: catálogo, busca, detalhe, sacolinha e deep link de WhatsApp. | 🟢 |
| **WhatsApp** | External System | Canal de envio do pedido e de contato; o app não conversa com API, apenas abre o deep link. | 🟢 |
| **Instagram** | External System | Perfil público da casa; o app fornece o link de saída. | 🟢 |
| **Google Fonts** | External System | Fornece as fontes Baloo 2 e Nunito Sans via CSS. | 🟢 |
| **GitHub + Actions** | External System | Repositório Git, histórico, branch `main` e workflow de extração de pacotes. | 🟢 |
| **Netlify** | External System | Hospedagem estática e CDN; publica a raiz do repositório sem build. | 🟢 |

## Relacionamentos

| De | Para | Propósito | Protocolo/formato | Confiança |
|---|---|---|---|---|
| Cliente | Sistema | Consultar cardápio, buscar, abrir itens, montar sacolinha | HTTPS/HTTP; navegador; HTML/CSS/JS | 🟢 |
| Sistema | WhatsApp | Abrir conversa com o número da casa e o texto do pedido | Deep link `https://wa.me/...?text=...` (URL) | 🟢 |
| Cliente | WhatsApp | Enviar o pedido/continuar a conversa | App/site do WhatsApp | 🟡 (comportamento humano) |
| Sistema | Google Fonts | Obter fontes visuais | HTTPS; CSS | 🟢 |
| Cliente | Instagram | Visitar o perfil | Link `https://www.instagram.com/caribeachbar` | 🟢 |
| Mantenedor | GitHub | Editar e publicar conteúdo | Git (push na `main`) | 🟢 |
| GitHub | Netlify | Acionar publicação | Integração de deploy da branch `main` | 🟢 (descrito no README) |
| Netlify | Sistema/Cliente | Servir o artefato estático | HTTPS | 🟢 |

## Observações de contexto

- 🟢 Não há autenticação, API, banco de dados ou processamento no servidor; o "sistema" é um artefato estático.
- 🟢 O WhatsApp é uma **saída do usuário** (deep link), não uma integração de API; o app não recebe retorno, status ou confirmação.
- 🟢 O Instagram e o Google Fonts são dependências externas de navegação/exibição.
- 🟢 O ciclo editorial é feito fora do sistema (GitHub → Netlify).
- 🟡 A relação Cliente → WhatsApp ocorre fora do sistema; o app só entrega o link com a mensagem pronta.
- 🟢 **Q2:** a manutenção é feita pelo desenvolvedor (Adriano), manualmente, a pedido do restaurante, até 2 atualizações/mês.
