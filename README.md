# Painel Gratuito — Projeto Transformar

Painel **só dos terapeutas** do **atendimento gratuito**.

Este repositório começou como uma **cópia fiel** do `painel` (atendimento pago), em `10/12/2026`.
A administração (fichas e terapeutas do gratuito) continua sendo feita pelo **painel de administrador já existente**;
aqui ficará apenas a parte do terapeuta.

## Diferenças planejadas em relação ao painel pago
- [x] Só terapeutas: sem entrada de administrador na tela e sem `login-admin` na API; a API recusa token de administrador. O código da tela de administrador foi removido do `index.html` (tela, modais, login, polling de notificações, agenda do admin, mapa, alertas de risco, exportações e funções órfãs).
- [x] Dados do gratuito separados dos do pago: mesmo banco Neon, tabelas com prefixo `g_` (`g_terapeutas`, `g_fichas_triagem`, `g_fichas_casal`, `g_agendamentos`, `g_admin_notificacoes`, `g_push_*`).
- [x] Visual bem diferente do painel pago: tema claro **verde-menta com azul-céu** (o pago é escuro, azul-marinho com verde-água), fonte Nunito, faixa degradê no topo, selo "Gratuito" ao lado do nome, marca e ícones novos (a marca é provisória: coração branco sobre degradê; troque `icons/` e as imagens do `index.html` quando houver a marca oficial).
- [ ] Ficha própria do atendimento gratuito (repositório à parte).
- [ ] O painel de administrador passa a gerenciar também os dados do gratuito.

## Dados: como funcionam as tabelas `g_`
- Na primeira chamada da API, cada tabela `g_x` é criada como **cópia da estrutura** da tabela `x` do painel pago (`CREATE TABLE ... (LIKE ... INCLUDING ALL)`), **sem os dados**. Por isso as tabelas do pago precisam existir no mesmo banco.
- As tabelas do gratuito começam **vazias**: os terapeutas e as fichas do gratuito serão cadastrados à parte.
- O prefixo vem de `TABLE_PREFIX` (padrão `g_`). O código **recusa** prefixo vazio ou inválido, para nunca escrever nas tabelas do pago.
- O painel do terapeuta não muda: a API troca os nomes das tabelas por dentro.
- **Pendente:** o painel de administrador (repositório `painel`) ainda não enxerga as tabelas `g_`; essa é a próxima etapa.

## Como rodar (Vercel)
Crie um projeto novo na Vercel apontando para este repositório e configure:

| Variável | Valor |
|---|---|
| `DATABASE_URL` | o **mesmo** banco Neon do painel pago |
| `AUTH_SECRET` | um segredo **novo e diferente** do painel pago (assim uma sessão de um painel nunca vale no outro) |
| `ADMIN_PASSWORD` | **não é mais usada** aqui |
| `TABLE_PREFIX` | opcional; padrão `g_` (nunca vazio) |

Para o aviso de sessão com o app fechado, veja `PUSH-SETUP.md` (as `VAPID_*` e o `CRON_SECRET` também devem ser **novos**, só deste painel).
