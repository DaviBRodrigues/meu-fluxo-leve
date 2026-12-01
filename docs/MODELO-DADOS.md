# Modelo de dados

Fonte da verdade: `supabase/migrations/` (13 arquivos). Todas as tabelas ficam em `public`
com RLS habilitada. `user_id` identifica o dono da linha.

## Enums

| Enum | Valores |
| --- | --- |
| `transaction_type` | `income`, `expense` |
| `recurrence_type` | `fixed`, `variable` |
| `app_role` | `admin`, `user` |
| `subscription_status` | `pending`, `trial`, `active`, `expired`, `cancelled` |

## profiles

`user_id` referencia `auth.users(id)` com `ON DELETE CASCADE` (exceção permitida).

| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | uuid PK | |
| `user_id` | uuid unique → auth.users | |
| `full_name` | text | |
| `is_test_user` | bool default false | conta de teste |
| `test_expiration_days` | int | |
| `test_expires_at` | timestamptz | expira por cron |
| `created_by` | uuid → auth.users | quem criou |
| `last_seen_at` | timestamptz | heartbeat |
| `is_active` | bool default true | false = bloqueado |
| `avatar_url` | text | bucket `avatars` |
| `subscription_status` | enum default `pending` | |
| `trial_started_at` / `trial_expires_at` | timestamptz | trial de 7 dias |
| `subscription_started_at` / `subscription_expires_at` | timestamptz | |
| `hotmart_subscriber_code` / `hotmart_transaction_id` | text | histórico de integração |
| `access_via_bypass` | bool default false | liberação manual |

Políticas: o próprio usuário lê/insere/atualiza; admin lê e atualiza todos e só exclui perfis
de teste.

## accounts

| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | uuid PK | |
| `user_id` | uuid → auth.users cascade | |
| `name` | text | |
| `type` | text | `checking`, `savings`, `credit_card`, `cash`, `investment` |
| `balance` | decimal(15,2) | só muda pela RPC `update_account_balance` |
| `color` / `icon` | text | |
| `is_active` | bool default true | só ativas entram em saldo e relatório |
| `created_at` / `updated_at` | timestamptz | trigger de `updated_at` |

Políticas: CRUD restrito a `auth.uid() = user_id`.

## categories

| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | uuid PK | |
| `user_id` | uuid → auth.users cascade | null em categorias padrão |
| `name` | text | |
| `type` | transaction_type | |
| `color` / `icon` | text | |
| `is_default` | bool default false | padrão são globais e não editáveis pelo usuário |
| `parent_id` | uuid → categories (SET NULL) | subcategoria hierárquica |
| `created_at` | timestamptz | |

Políticas: SELECT libera `is_default = true` ou a própria; INSERT/UPDATE/DELETE só da própria
e nunca em padrão.
Categorias padrão de despesa: Moradia, Alimentação, Transporte, Lazer, Saúde, Educação,
Compras, Outros, Dívida. Padrão de receita: Salário, Freelance, Investimentos, Outros.

## transactions

| Coluna | Tipo | Observação |
| --- | --- | --- |
| `id` | uuid PK | |
| `user_id` | uuid → auth.users cascade | |
| `account_id` | uuid → accounts cascade | |
| `category_id` | uuid → categories RESTRICT | |
| `type` | transaction_type | |
| `amount` | decimal(15,2) CHECK > 0 | |
| `description` | text | |
| `date` | date default CURRENT_DATE | local, `YYYY-MM-DD` |
| `recurrence` | recurrence_type default `variable` | |
| `is_recurring` | bool default false | |
| `recurring_day` | int 1–31 | |
| `notes` | text | |
| `is_installment` | bool default false | |
| `installment_count` / `installment_number` | int | |
| `installment_group_id` | uuid | agrupa as parcelas |
| `created_at` / `updated_at` | timestamptz | |

Políticas: CRUD só do dono.
Índices: `(user_id, date)`, `(user_id, type)`, `account_id`, `category_id`.

## budgets

`user_id`, `category_id`, `amount > 0`, `month 1–12`, `year 2020–2100`,
unique `(user_id, category_id, month, year)`. CRUD só do dono.
Índice `(user_id, year, month)`.

## savings_goals

`name`, `target_amount > 0`, `current_amount >= 0`, `target_date`, `color`, `icon`,
`is_completed`. CRUD só do dono. Índice `user_id`.

## spending_alerts

`category_id`, `threshold_amount > 0`, `threshold_percentage 1–100`, `is_active`.
CRUD só do dono.

## recurring_reminders

`description`, `amount > 0`, `type`, `category_id`, `account_id`, `day_of_month 1–31`,
`is_active`, `last_reminded_at`. CRUD só do dono.

## investment_categories

`user_id`, `name`, `color`, `icon`, `is_default`. SELECT libera padrão; escrita só da própria.
Padrões: Renda Fixa, Ações, Fundos Imobiliários, Criptomoedas, Tesouro Direto, Poupança.

## investments (caixinhas)

`name`, `category_id`, `current_amount`, `initial_amount` (o que já estava guardado),
`target_amount`, `color`, `icon`, `notes`, timestamps. CRUD só do dono.

## investment_transactions

`investment_id` (cascade), `account_id`, `type` (`deposit` | `withdrawal` | `yield`),
`amount`, `description`, `date`. SELECT/INSERT/DELETE do dono (sem UPDATE).
`deposit` debita a conta, `withdrawal` credita, `yield` só aumenta a caixinha.

## activity_logs

| Coluna | Tipo | Observação |
| --- | --- | --- |
| `action_type` | text | `create`, `update`, `delete` |
| `entity_type` | text | `transaction`, `account`, `investment`, `goal`, ... |
| `entity_id` | uuid | |
| `entity_description` | text | |
| `original_data` / `new_data` | jsonb | antes/depois |
| `amount` | numeric(12,2) | |
| `is_deleted` | bool default false | exclusão lógica |
| `created_at` | timestamptz | horário completo na UI |

Políticas: dono lê/insere/exclui; admin lê todos.
Índices: `user_id`, `created_at DESC`, `entity_type`.

## user_roles

`user_id` → auth.users cascade, `role app_role`, unique `(user_id, role)`.
Políticas: o usuário lê os próprios papéis; admin lê/insere/atualiza/exclui.

## access_codes

`code` unique, `description`, `is_active`, `max_uses`, `current_uses`, `created_by`,
`expires_at`, `is_bypass`. Só admin gerencia.

## test_user_credentials

`user_id`, `email`, `password`, `full_name`, `created_by`. Só admin lê/insere/exclui.
Índice `user_id`.

## subscription_events

`user_id`, `email`, `event_type`, `hotmart_transaction_id`, `hotmart_subscriber_code`,
`raw_payload jsonb`, `processed`, `error_message`. Só admin lê.
Índices `email` e `user_id`.

## Storage

Bucket `avatars` (público em leitura). Upload/update/delete só na pasta `auth.uid()`.

## Funções SQL

| Função | Efeito | Acesso |
| --- | --- | --- |
| `update_account_balance(p_account_id, p_amount_change)` | soma ao saldo e atualiza `updated_at` | SECURITY DEFINER |
| `has_active_access(_user_id)` | admin, `access_via_bypass`, `active` no prazo ou `trial` no prazo | SECURITY DEFINER, estável |
| `has_role(_user_id, _role)` / `is_admin(_user_id)` | checagem de papel sem recursão de RLS | SECURITY DEFINER, estável |
| `validate_access_code(code_input)` | valida código ativo, não expirado, com uso disponível, e incrementa `current_uses` | SECURITY DEFINER, `GRANT EXECUTE` a `anon` e `authenticated` |
| `update_updated_at_column()` | mantém `updated_at` | trigger |

## Extensões

`pg_cron` e `pg_net` habilitadas (usadas pelo cron de limpeza de contas de teste).
