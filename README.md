# Equilibra — Sistema Financeiro Pessoal

> Aplicação web de controle financeiro pessoal em português (pt-BR): contas, receitas e despesas, orçamentos, investimentos em "caixinhas", metas, relatórios, análise por IA e liberação de acesso por assinatura.

**App publicado:** https://equilibrasistemafinanceiro.lovable.app
**Idioma da interface:** português do Brasil (todos os textos de tela)

---

## Se você é uma IA lendo este repositório

Comece por aqui, nesta ordem:

1. [`AGENTS.md`](AGENTS.md) — regras obrigatórias para mexer no código (o que nunca fazer).
2. [`docs/REGRAS-DE-NEGOCIO.md`](docs/REGRAS-DE-NEGOCIO.md) — as regras de negócio que o usuário definiu (saldo, transferências, parcelas, exclusões).
3. [`docs/MODELO-DADOS.md`](docs/MODELO-DADOS.md) — todas as tabelas, colunas, enums, políticas RLS e funções SQL.
4. [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md) — como o código está organizado e por onde uma ação passa.
5. [`docs/FUNCIONALIDADES.md`](docs/FUNCIONALIDADES.md) — o que cada tela faz.
6. [`docs/FUNCOES-BACKEND.md`](docs/FUNCOES-BACKEND.md) — as funções server-side e a chamada de IA.

Resumo em uma frase por regra crítica:

- **Nunca calcule saldo no navegador.** Saldo muda só pela função SQL `update_account_balance` (RPC atômico).
- **Nunca exclua de verdade no fluxo normal.** É soft delete (`is_deleted` / `is_active`) + registro em `activity_logs`; exclusão física só na tela `/historico`.
- **Toda tabela nova precisa de RLS habilitada, políticas e `GRANT`**, senão fica inacessível.
- **Datas sempre em fuso local e no formato `YYYY-MM-DD`.**
- **Chamadas de IA só em função server-side** pelo gateway da Lovable; nunca no navegador.

---

## Stack

| Camada | Tecnologia |
| --- | --- |
| Front-end | React 18, TypeScript 5, Vite 5 |
| Estilo | Tailwind CSS 3, shadcn/ui (Radix UI), `class-variance-authority`, `tailwind-merge` |
| Dados no cliente | TanStack Query 5, `react-hook-form` + Zod |
| Gráficos | Recharts |
| Animações | framer-motion, react-countup |
| Roteamento | react-router-dom 6 |
| Notificações | sonner + toast do shadcn/ui |
| Paleta de comandos | cmdk |
| Importação de arquivo | papaparse |
| Backend | Lovable Cloud (Supabase): Auth, Postgres + RLS, Edge Functions em Deno, Storage, `pg_cron` |
| IA | Modelo `google/gemini-3-flash-preview` via Lovable AI Gateway, com function calling |
| Testes | Vitest + Testing Library (`src/test`) |

Não há servidor próprio no repositório: o backend é o Lovable Cloud. Não adicione Node/Python server ao código.

---

## Como rodar

```sh
npm install      # ou bun install
npm run dev      # abre em http://localhost:8080
npm run build    # build de produção
npm run lint     # eslint
npm run test     # vitest run
```

Variáveis de ambiente do front-end (`.env`, geradas automaticamente):
`VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_PROJECT_ID`.
Não edite `.env` nem `src/integrations/supabase/*` — são gerados.

---

## Estrutura

```text
src/
  App.tsx                rotas + ProtectedRoute (login, assinatura, conta desativada)
  pages/                 uma tela por rota (15 arquivos)
  components/
    layout/              shell do app: sidebar, header, tema de layout
    transactions/        formulário, lista, filtros, lançamento em lote, transferência
    dashboard/           cards, insights de IA, projeção, tracker de parcelas
    investments/         caixinhas: card, formulário, histórico
    reports/             relatórios e análise inteligente
    admin/               gestão de usuários, códigos de acesso
    settings/            preferências do usuário
    tutorial/            onboarding interativo de 15 passos
    shared/              paleta de comandos, ajuda de atalhos, confirmations
    ui/                  primitivos shadcn/ui
  contexts/              Auth, LayoutTheme, Privacy, SimpleMode, Filters, Shortcuts
  hooks/                 um hook por domínio (useTransactions, useAccounts, ...)
  integrations/supabase/ cliente gerado (não editar)
  lib/                   utilitários (formatadores, cn)
  types/                 tipos de domínio
  test/                  setup e testes do Vitest
supabase/
  migrations/            schema versionado (fonte da verdade do banco)
  functions/             7 Edge Functions em Deno
public/                  estáticos e llms.txt
docs/                    documentação lida por IA e por humanos
```

---

## Rotas

| Rota | Tela | Acesso |
| --- | --- | --- |
| `/auth` | Login, cadastro e código de acesso | público |
| `/` | Dashboard (abas Visão geral, Análise, Conquistas) | logado + assinatura |
| `/transacoes` | Receitas e despesas unificadas, lançamento em lote | logado + assinatura |
| `/receitas`, `/despesas` | Redirecionam para `/transacoes?type=...` | logado + assinatura |
| `/contas` | Contas, saldos, "Recalcular saldos" | logado + assinatura |
| `/investimentos` | Caixinhas | logado + assinatura |
| `/orcamentos` | Orçamentos por categoria | logado + assinatura |
| `/metas` | Metas de economia | logado + assinatura |
| `/relatorios` | Relatórios e análise inteligente | logado + assinatura |
| `/configuracoes` | Preferências, estilo de vida para a IA, modo simplificado | logado + assinatura |
| `/historico` | Auditoria e exclusão definitiva | logado + assinatura |
| `/admin` | Administração (só role `admin`) | logado + assinatura + role |
| `/checkout` | Planos e liberação de acesso | logado, sem exigir assinatura |
| `*` | Não encontrado | público |

---

## Modelo de dados (resumo)

16 tabelas em `public`: `profiles`, `accounts`, `categories`, `transactions`, `budgets`,
`savings_goals`, `spending_alerts`, `recurring_reminders`, `investment_categories`,
`investments`, `investment_transactions`, `activity_logs`, `user_roles`, `access_codes`,
`test_user_credentials`, `subscription_events`.

Enums: `transaction_type` (`income`/`expense`), `recurrence_type` (`fixed`/`variable`),
`app_role` (`admin`/`user`), `subscription_status` (`pending`/`trial`/`active`/`expired`/`cancelled`).

Funções SQL: `update_account_balance`, `has_active_access`, `has_role`, `is_admin`,
`validate_access_code`, `update_updated_at_column`.

Detalhe completo, coluna por coluna e política por política: [`docs/MODELO-DADOS.md`](docs/MODELO-DADOS.md).

---

## Assinatura

| Plano | Preço | Ciclo |
| --- | --- | --- |
| Básico | R$ 59,90 | mensal |
| Essencial | R$ 39,90 | trimestral |
| Premium | R$ 29,90 | semestral |

- Trial automático de 7 dias no cadastro.
- A liberação é decidida pela função SQL `has_active_access(user_id)`: admin, `access_via_bypass`, assinatura `active` dentro do prazo ou `trial` dentro do prazo.
- O checkout hoje é simulado (function `activate-subscription`); nenhum provedor de pagamento real está conectado.

---

## IA

A análise financeira vai do navegador para a Edge Function `ai-financial-analysis`, que chama
`google/gemini-3-flash-preview` pelo Lovable AI Gateway e recebe a resposta estruturada via
function calling (`return_insights`). O usuário pode escrever um perfil de estilo de vida em
`/configuracoes`; esse texto entra no prompt de sistema para contextualizar os alertas.
O resultado fica em cache no `localStorage` por 1 hora.

---

## Segurança

- RLS habilitada em todas as tabelas de aplicação; políticas por `auth.uid()`.
- `user_roles` + `is_admin()` / `has_role()` ( SECURITY DEFINER ) para RBAC, sem derivar privilégio de metadata editável.
- Cadastro exige código de acesso validado pela RPC `validate_access_code`.
- Heartbeat de sessão a cada 5 s: se o usuário for removido ou a sessão revogada, o token é limpo e a tela recarrega.
- Credenciais de contas de teste só aparecem para admin.
- Senhas nunca são expostas no código do app; segredos server-side ficam no cofre do projeto.

---

## Onde mudar o quê

| Quero mexer em | Comece em |
| --- | --- |
| Uma tela | `src/pages/<Tela>.tsx` |
| Uma regra de saldo ou lançamento | `src/hooks/useTransactions.ts` + migração com `update_account_balance` |
| Layout/tema | `src/index.css`, `src/contexts/LayoutThemeContext.tsx`, `tailwind.config.ts` |
| Texto de tela | o próprio componente (manter em pt-BR) |
| Banco | nova migração em `supabase/migrations/` (nunca editar as antigas) |
| Lógica server-side | `supabase/functions/<nome>/index.ts` |
