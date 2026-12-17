# Permissões e Papéis — caribe-beach-bar-cardapio

> Gerado pelo **Detetive** (Reversa 1.3.7) em 2026-12-17
> Fontes: `index.html`, `netlify.toml`, `.github/workflows/extrair-pacotes.yml`, `.gitignore`, `git log`.
> Escala: 🟢 CONFIRMADO · 🟡 INFERIDO · 🔴 LACUNA
> **Atualização de validação (Revisor, 2026-12-17):** ver Q2/Q4/Q7 em `questions.md`.

## 1. Resumo

🟢 **Não existe RBAC, ACL, autenticação, sessão, login, cadastro de usuários ou painel administrativo no sistema.** A aplicação é estática e pública. Todo visitante tem exatamente as mesmas capacidades de navegação e montagem de pedido; o pedido é enviado ao WhatsApp, fora do sistema.

🟢 A gestão de conteúdo e a publicação ocorrem **fora da aplicação**, por quem tem permissão de escrita no repositório/branch `main` e/ou acesso ao projeto Netlify. O workflow do GitHub Actions usa o `GITHUB_TOKEN` com `contents: write` (L6–L7 do workflow).

🟢 Não há dados pessoais de clientes, senhas, cookies ou analytics no repositório ou no código.

## 2. Atores

| Ator | Como é identificado | Onde atua | Observação | Confiança |
|---|---|---|---|---|
| **Visitante / cliente** | anônimo (sem login) | navegador; app estático | única persona-fim do sistema | 🟢 |
| **Mantenedor do repositório** | conta GitHub com permissão de push na `main` | edição de arquivos, commits, push | controla conteúdo e publicação; permissões reais definidas no GitHub, não no código | 🟢 |
| **GitHub Actions (bot)** | `GITHUB_TOKEN` do workflow | extrai `pacotes/*.zip` e commita | atuação automática disparada por push em `pacotes/**` | 🟢 |
| **Netlify** | integração do repositório | publicação estática | publica a raiz; cache por rota | 🟢 |
| **Atendente do restaurante** | pessoa no WhatsApp | recebe a mensagem fora do sistema | não há conta nem acesso ao app | 🟡 (inferido do fluxo de negócio) |

- 🟢 Não há evidência de outros papéis (admin, gerente, garçom, cliente cadastrado); **Q2** confirma que a manutenção do cardápio é feita pelo desenvolvedor (Adriano) fora do app, até 2 atualizações/mês.

## 3. Matriz de capacidades

| Capacidade | Visitante | Mantenedor (push) | GitHub Actions | Netlify |
|---|---|---|---|---|
| Ver cardápio, buscar, filtrar | ✅ (público) | ✅ | — | — |
| Abrir detalhe, escolher variante/gin/quantidade | ✅ | ✅ | — | — |
| Adicionar/alterar/remover itens da sacolinha (local, em memória) | ✅ | ✅ | — | — |
| Gerar/enviar pedido via deep link do WhatsApp | ✅ | ✅ | — | — |
| Ver código-fonte, dados (`MENU_DATA`), preços e imagens | ✅ (arquivos públicos no site/repo) | ✅ | — | — |
| Editar cardápio/preços/textos | ❌ (não há UI de edição) | ✅ | — | — |
| Fazer commit/push na `main` | ❌ | ✅ (conforme permissão GitHub) | ✅ (via `git push` do workflow) | — |
| Disparar workflow de extração | ❌ | ✅ (push em `pacotes/**`) | — | — |
| Alterar configuração de deploy/cache | ❌ | ✅ (acesso ao repositório/Netlify) | — | ✅ (aplica config) |
| Publicar o site | ❌ | ✅ (por push) | — | ✅ (deploy) |
| Acessar área administrativa / dados de clientes | ❌ (não existe) | ❌ (não existe) | ❌ | ❌ |
| Autenticar-se / manter sessão | ❌ (não existe) | — | — | — |

Legenda: ✅ permitido · ❌ não permitido/não existe · — não se aplica.

🟡 As permissões do mantenedor e do bot são **fatos de plataforma** (GitHub) e não podem ser verificadas no código da aplicação; a matriz usa a descrição do workflow e do fluxo de commits.

## 4. Onde as permissões são aplicadas

| Camada | Mecanismo | Efeito | Confiança |
|---|---|---|---|
| Aplicação (navegador) | nenhum | qualquer visitante pode usar todo o app; não há verificação de identidade | 🟢 |
| GitHub | permissões do repositório/branch (fora do código) | controle real de quem edita/publica | 🟡 |
| GitHub Actions | workflow com `permissions: contents: write` | permite commit/push automático após extrair zips | 🟢 |
| Netlify | integração do repositório | publica o que está na branch conectada | 🟢 |
| HTTP/estático | nenhum | sem autenticação; qualquer um pode baixar o HTML e assets | 🟢 |

## 5. Dados e exposição

| Categoria | Exemplos | Quem acessa | Confiança |
|---|---|---|---|
| **Públicos por design** | cardápio, preços, fotos, WhatsApp, Instagram, endereço resumido | qualquer visitante | 🟢 |
| **Públicos por consequência da arquitetura** | HTML com `MENU_DATA`, `fonte/index.html`, `assets/`, `fotos-originais/`, `docs/` | qualquer visitante que acessar os caminhos, se publicados | 🟢 **Q4:** decisão de restringir a publicação às pastas do cardápio |
| **Internos/operacionais** | histórico Git, credenciais do GitHub/Netlify | mantenedores/admin | 🟢 |
| **Dados pessoais de clientes** | nenhum coletado | — | 🟢 |
| **Segredos** | `.env`, chaves, tokens (previstos no `.gitignore`) | não presentes no repositório | 🟢 |

🟢 O `.gitignore` (commit `0c84c3d`) cobre `.env*`, chaves, certificados, `credentials*`, `*secret*`, `*token*`, `.netlify/`, além de artefatos de SO/editores e pastas de build. 🟢 Não há segredos detectados no repositório.

## 6. Limitações e observações de segurança

- 🟢 **Limites de cliente não são controle de acesso:** quantidade máxima 99, `maxlength="200"`, bloqueio de gin em variante sem álcool e remoção de linhas são regras de UX/negócio, não barreiras de segurança (todo o código está no navegador).
- 🟢 **Sem validação de servidor:** não há servidor; nenhuma regra de pedido ou preço é validada fora do navegador.
- 🟢 **Conteúdo público:** preços, fotos e contatos são abertos por natureza.
- 🟢 **Q4:** publicar apenas o cardápio; restringir a pasta de saída ou bloquear as pastas de manutenção no deploy.
- 🟡 **Workflow com escrita:** qualquer pessoa com push em `pacotes/**` consegue disparar a extração de zips e o commit resultante; a confiança recai sobre quem tem permissão de push no repositório.
- 🟢 **Sem auditoria/logs de negócio:** não há registro de pedidos, acessos ou alterações; a única trilha é o histórico Git.
- 🟢 **Q2:** o mantenedor é o desenvolvedor (Adriano), fora do app; o sistema continua sem autenticação, login ou painel administrativo.

## 7. Recomendação para as specs

🟢 Ao especificar, modelar explicitamente:
1. Persona única **Visitante/Cliente** — sem autenticação.
2. Persona operacional **Mantenedor** — fora do app, via repositório; documentar o processo de edição/publicação.
3. **Não** criar RBAC/ACL/login no sistema sem demanda explícita do negócio (não há sinal no legado).
4. Definir política de publicação para pastas internas (`fonte/`, `fotos-originais/`, `docs/`) e de permissão do workflow.
