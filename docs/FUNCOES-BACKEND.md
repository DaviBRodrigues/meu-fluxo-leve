# Funções server-side (Edge Functions)

Todas em `supabase/functions/<nome>/index.ts`, Deno, com CORS e `OPTIONS` tratados.
Servem para o que o navegador não pode fazer sozinho: usar chave de serviço, validar papel,
falar com a IA.

| Function | O que faz | Quem pode chamar |
| --- | --- | --- |
| `activate-subscription` | `start_trial` abre trial de 7 dias; `simulate_payment` libera o plano escolhido (`basic` 1 mês, `essential` 3 meses, `premium` 6 meses) | usuário autenticado |
| `admin-create-user` | cria usuário (incluindo conta de teste com expiração) com chave de serviço | admin |
| `admin-delete-user` | remove usuário definitivamente | admin |
| `admin-list-users` | lista usuários com papel, estado e credenciais de teste | admin |
| `admin-toggle-user-active` | ativa/desativa o acesso de um usuário | admin |
| `ai-financial-analysis` | monta o prompt com os dados financeiros e o perfil do usuário, chama o modelo e devolve insights estruturados | usuário autenticado |
| `cleanup-test-users` | apaga contas de teste vencidas (cron) | cron |

## `ai-financial-analysis`

- Recebe `financialData` (obrigatório) e `userProfile` (opcional) no corpo.
- O `userProfile` é o texto de estilo de vida que o usuário escreve em `/configuracoes`;
  entra no prompt de sistema com a instrução de contextualizar alertas a partir dele.
- Chama `https://ai.gateway.lovable.dev/v1/chat/completions` com
  `model: "google/gemini-3-flash-preview"` e function calling (`return_insights`), que obriga a
  resposta no formato `{ insights: [...] }`.
- A resposta é classificada em positivo, atenção ou alerta e a UI guarda em cache por 1 hora.
- A chave do gateway é lida no servidor; nunca vai para o navegador.

## Variáveis de ambiente server-side

`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` e a chave do gateway de IA
são lidas com `Deno.env.get` dentro das functions. Não existem no código de front-end.

## Deploy e cron

- Functions são implantadas pelo backend do projeto; uma function que precisa estar no ar depois
  de um push é implantada pela conversa.
- `pg_cron` e `pg_net` estão habilitados; o cron chama `cleanup-test-users` para apagar contas de
  teste vencidas.

## Como uma function deve tratar erro

Checar `response.ok` antes de ler o corpo, logar status e corpo, e devolver os dois em JSON com
os cabeçalhos de CORS. Um `500` genérico esconde a causa real.
