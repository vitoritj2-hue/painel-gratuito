# Painel Gratuito — Projeto Transformar

Painel **só dos terapeutas** do **atendimento gratuito**.

Este repositório começou como uma **cópia fiel** do `painel` (atendimento pago), em `10/12/2026`.
A administração (fichas e terapeutas do gratuito) continua sendo feita pelo **painel de administrador já existente**;
aqui ficará apenas a parte do terapeuta.

## Diferenças planejadas em relação ao painel pago
- [ ] Só terapeutas: remover a entrada de administrador (tela e `login-admin` na API).
- [ ] Dados do gratuito separados dos do pago (ficha, terapeutas, agenda).
- [ ] Visual bem diferente do painel pago, para ninguém confundir os dois.
- [ ] Ficha própria do atendimento gratuito (repositório à parte).
- [ ] O painel de administrador passa a gerenciar também os dados do gratuito.

## Como rodar (Vercel)
Variáveis de ambiente do projeto na Vercel: `DATABASE_URL`, `AUTH_SECRET` (e, para o aviso com o app fechado, as `VAPID_*` e `CRON_SECRET`; veja `PUSH-SETUP.md`).
