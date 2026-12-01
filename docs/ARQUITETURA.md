# Arquitetura

## Visão geral

Equilibra é uma SPA React (Vite + TypeScript) sem servidor próprio. A persistência, a
autenticação e a lógica sensível ficam no Lovable Cloud (Postgres com RLS, Auth, Storage,
Edge Functions em Deno). O navegador nunca decide saldo nem privilégio.

```text
Navegador (React)
  ├─ contexts  → sessão, tema, privacidade, modo simplificado, filtros, atalhos
  ├─ pages     → uma por rota
  ├─ components→ blocos por domínio
  └─ hooks     → um por domínio de dados
        │
        ├─→ Postgres via supabase-js  (RLS decide o que o usuário vê)
        └─→ Edge Functions (Deno)     (admin, assinatura, IA)
                 │
                 └─→ Lovable AI Gateway (google/gemini-3-flash-preview)
```

## Ciclo de vida de uma ação

1. A tela chama um hook (`src/hooks/use*.ts`).
2. O hook usa TanStack Query para ler/escrever no Postgres com o cliente de `src/integrations/supabase/client.ts`.
3. O Postgres aplica RLS (`auth.uid()`) e, quando muda dinheiro, o hook chama a RPC `update_account_balance`.
4. O hook grava um registro em `activity_logs` (criar/editar/excluir).
5. A UI re-renderiza a partir do cache do Query; toasts do sonner confirmam.

## Roteamento e proteção

`src/App.tsx` define as rotas e o `ProtectedRoute`, que decide em três camadas:

- sem sessão → `/auth`
- conta desativada → tela `Deactivated`
- sem acesso ativo (`has_active_access` via `src/hooks/useSubscription.ts`) → `/checkout`

`/receitas` e `/despesas` são redirecionamentos para `/transacoes?type=income|expense`,
preservando o hash para abrir o formulário já preenchido.

## Composição de providers

```text
ErrorBoundary
  QueryClientProvider
    TooltipProvider + Toaster + Sonner
      BrowserRouter
        AuthProvider
          LayoutThemeProvider
            PrivacyProvider
              SimpleModeProvider
                FiltersProvider
                  ShortcutsProvider
                    Rotas
```

### Contexts

| Context | O que controla |
| --- | --- |
| `AuthContext` | sessão, perfil, conta desativada, cadastro com código de acesso |
| `LayoutThemeContext` | personalidade visual do layout (preset salvo) |
| `PrivacyContext` | modo privacidade: mascara valores monetários |
| `SimpleModeProvider` | modo simplificado: esconde recursos avançados |
| `FiltersProvider` | filtros globais de período/categoria compartilhados entre telas |
| `ShortcutsProvider` | atalhos de teclado e paleta de comandos |

## Organização de componentes

- `layout/` — sidebar, header e o shell responsivo; o menu marca itens como `advanced` para escondê-los no modo simplificado.
- `transactions/` — formulário de lançamento (com "salvar e adicionar outra"), lançamento em lote estilo planilha, lista com agrupamento por data relativa, seleção múltipla, duplicação, filtros e modo compacto.
- `dashboard/` — cards animados, aces rápidos, insights de IA, projeção de fim de mês, tracker de parcelas, badges.
- `investments/` — caixinhas: card, formulário (com "já tenho guardado"), histórico de aportes/resgates/rendimentos.
- `reports/` — relatórios, saldo em conta e análise inteligente.
- `admin/` — usuários, papéis, códigos de acesso, contas de teste.
- `settings/` — preferências, estilo de vida para a IA, modo simplificado.
- `tutorial/` — onboarding de 15 passos, salvo em `localStorage`.
- `shared/` — paleta de comandos (cmdk), diálogo de atalhos.
- `ui/` — primitivos shadcn/ui.

## Estilo

Tokens semânticos em `src/index.css` (fundo, card, primária, receita, despesa, gráfico 1–5,
sidebar). `tailwind.config.ts` liga esses tokens às classes. Paletas customizadas e presets de
layout são aplicados por um script inline no `index.html` antes da primeira pintura, para evitar
piscada de tema.

## Banco

Schema versionado em `supabase/migrations/`, uma migração por mudança, aplicadas em ordem.
Nenhuma migração aplicada é editada. Detalhe em [`MODELO-DADOS.md`](MODELO-DADOS.md).

## Backend server-side

Sete Edge Functions em `supabase/functions/`. Detalhe em [`FUNCOES-BACKEND.md`](FUNCOES-BACKEND.md).

## Testes

Vitest + Testing Library, configuração em `vitest.config.ts`, setup em `src/test/setup.ts`.
Rodar com `npm run test`.
