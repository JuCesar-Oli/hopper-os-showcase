# Hopper OS: plataforma de gestão multiempresa

> **Vitrine do projeto.** O Hopper OS é o produto da **Hopper Software**, a minha empresa, e está **em produção** atendendo negócios reais. O código é privado. Este repositório mostra o que a plataforma faz, como foi construída e por quê.

O Hopper OS é uma plataforma web **multiempresa (multi-tenant)**: um único sistema e um único login atendem vários negócios, de tipos diferentes, e cada um vê **somente os seus dados**. Cada empresa liga só os módulos de que precisa, e a interface se adapta ao tipo de negócio.

## Tipos de negócio atendidos

| Tipo | Principais módulos |
|---|---|
| **Alimentação** (restaurantes, cafeterias) | Cardápio digital público, pedidos, mesas, tela da cozinha (KDS), caixa, estoque, fichas técnicas e CMV, compras com leitura de NF-e, despesas, clientes, marketing e relatórios |
| **Serviços com agendamento** (barbearia, clínica, salão, estética) | Agenda interativa, página pública de agendamento, confirmação de horários, comissões, despesas e relatórios de serviços |
| **Energia solar** | Portal público com simulador, CRM em kanban, orçamentos com versões e link de aceite, contratos, instalações com checklist, ordens de serviço com SLA, monitoramento de usinas, financeiro e campanhas |

**Recursos comuns a todos:**
- central de ajuda com busca;
- WhatsApp integrado;
- app instalável para a equipe (PWA) com notificações no celular;
- módulo fiscal ativável por empresa;
- importador de planilhas;
- auditoria e lixeira de 30 dias;
- aparência configurável, com prévia antes de publicar.

## Telas

> Todas as imagens usam as **empresas de demonstração** do próprio sistema, com **dados fictícios**. Nenhum cliente real aparece.

| Portal público com simulador (energia solar) | Agendamento online (barbearia) |
|---|---|
| ![Portal solar](imagens/01-portal-solar.png) | ![Agendamento público](imagens/02-agendamento-publico.png) |

| Painel do dia | Agenda por profissional |
|---|---|
| ![Painel](imagens/04-painel-inicio.png) | ![Agenda](imagens/05-agenda.png) |

| CRM em kanban | Ordens de serviço com SLA |
|---|---|
| ![CRM](imagens/06-crm-solar.png) | ![Ordens de serviço](imagens/07-ordens-de-servico.png) |

| Monitoramento de usinas | No celular |
|---|---|
| ![Usinas](imagens/08-usinas.png) | <img src="imagens/03-agendamento-celular.png" alt="Agendamento no celular" width="260"> |

## Arquitetura

```
 Cardápio / agendamento público ─┐        ┌─ Painel da equipe (PWA)
                                 ▼        ▼
                      Next.js (App Router, Server Actions)
                                 │
           Camada de módulos (pedidos, caixa, agenda, solar, fiscal…)
           ├─ autenticação + permissões por perfil e por tipo de negócio
           ├─ isolamento por empresa: toda consulta filtrada no servidor
           └─ auditoria de cada ação sensível
                                 │
                 PostgreSQL (Drizzle ORM, migrações só aditivas)
                                 │
       Armazenamento de arquivos · Web Push · WhatsApp · backups diários
```

## Decisões técnicas e por quê

| Decisão | Por quê |
|---|---|
| **Next.js + React + TypeScript** | Páginas públicas rápidas e painel interativo no mesmo projeto, com tipos do banco até a tela |
| **PostgreSQL + Drizzle ORM** | Banco relacional robusto e consultas tipadas. As migrações são versionadas e só **aditivas**, então uma atualização nunca apaga dados |
| **Multiempresa no mesmo banco** | Mais barato e simples de operar. O isolamento é garantido no servidor, nunca pela tela |
| **Módulos ligáveis por empresa** | Desligar um módulo esconde o menu e bloqueia o endereço, mas **nunca apaga dados** |
| **Zod** | Valida tudo o que chega de formulário, planilha ou link antes de tocar no banco |
| **PWA + Web Push** | A equipe instala o sistema no celular sem loja de aplicativos e recebe avisos de novo pedido ou horário |
| **Tailwind CSS + motion** | Interface consistente, com animações que respeitam a opção "reduzir movimento" |
| **Deploy em nuvem com backup** | Backup diário e backup antes de cada publicação |

## Segurança e LGPD

- **Uma empresa nunca vê nem mexe em dados de outra.** Toda consulta é filtrada pela empresa em uso, e todo id que chega de formulário, planilha ou link é conferido no servidor.
- **Teste de proteção automático:** o teste falha se alguma tela, ação ou rota ficar sem conferência de login e permissão.
- **Login protegido:** bloqueio automático após tentativas erradas, senhas guardadas com hash (bcrypt) e sessões com prazo de validade.
- **Dados pessoais cifrados:** CPF e CNPJ são criptografados no banco, e o certificado digital A1 também fica cifrado.
- **LGPD:** consentimento com data, descadastro pelo WhatsApp e exportação e anonimização dos dados do cliente.
- **Auditoria:** cada troca de empresa, exportação e importação é registrada.
- **Ninguém é apagado:** usuários são desativados e perdem o acesso na hora, mas o histórico é mantido.

## Testes

- **230 testes automatizados** (`node:test` + `tsx`), todos passando, incluindo o teste que garante proteção em todas as rotas.
- **45 roteiros de teste ponta a ponta** no navegador, cobrindo fluxos completos: pedido, caixa, agendamento e tentativas forjadas de acessar dados de outra empresa.
- **Empresas de demonstração** com dados fictícios, para testar sem tocar em clientes reais.

## Stack

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle%20ORM-C5F74F?logo=drizzle&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?logo=zod&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

## Autoria

Desenvolvido por **Juliano (JuCesar-Oli)**, fundador da Hopper Software, em coautoria com **Claude (Anthropic)**.

---

## 🇺🇸 In English

**Hopper OS** is a multi-tenant management platform built by my company, Hopper Software, and **running in production** for real businesses. One system with one login serves restaurants, appointment-based services (barbershops, clinics, salons) and solar energy companies, and each business sees only its own data. Its modules cover digital menus, orders, kitchen display, cashier, inventory, appointments, CRM, service orders and finance, among others. The stack is Next.js, React, TypeScript, PostgreSQL with Drizzle and Tailwind, delivered as a PWA. Tenant isolation is enforced on the server, and an automated test fails if any route lacks auth checks. Personal data is encrypted, with LGPD support (consent, export, anonymization). There are 230 automated tests and 45 end-to-end scenarios. The source code is private, and this repository is a showcase. Co-authored with Claude (Anthropic).
