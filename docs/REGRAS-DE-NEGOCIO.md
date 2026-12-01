# Regras de negócio

Estas regras foram definidas pelo dono do produto. Nenhuma mudança de comportamento deve
contrariá-las sem um pedido explícito.

## Dinheiro e saldos

- **Saldo nunca é calculado no navegador.** Toda alteração passa pela RPC `update_account_balance`, que soma ao valor atual no banco. Motivo: evitar divergência entre tela e banco.
- **Só contas ativas entram no saldo global e nos relatórios.** Conta desativada permanece no cadastro, mas não conta como dinheiro disponível.
- **Ferramenta "Recalcular saldos"** na tela de contas ressincroniza o saldo somando o histórico completo da conta.
- **Saldo "em conta" dos relatórios ignora as caixinhas de investimento**, para mostrar o que realmente pode ser gasto.

## Receitas, despesas e transferências

- Transferência entre contas debita uma e credita outra, mas **não entra no total de receitas nem de despesas** — senão inflaria o fluxo de caixa.
- Despesas parceladas são ligadas por `installment_group_id` e **só a parcela do mês corrente afeta o saldo** na criação. É possível excluir uma parcela ou o grupo inteiro.
- Recorrência: `fixed` ou `variable`, com dia de vencimento entre 1 e 31.
- O lançamento em lote permite definir conta, data e tipo uma vez e preencher várias linhas de descrição, categoria e valor.

## Categorias e orçamentos

- Categorias aceitam subcategorias por `parent_id`.
- Orçamento é por categoria, mês e ano, com cor de saúde do gasto: azul abaixo de 70%, amarelo 70–80%, laranja 80–100%, vermelho acima de 100%.

## Investimentos (caixinhas)

- Depósito debita a conta bancária; retirada credita a conta.
- **Rendimento aumenta o saldo da caixinha sem mexer na conta bancária.**
- "Já tenho guardado" define o valor inicial sem debitar conta alguma.
- Ao excluir uma caixinha, o usuário escolhe em qual conta recebe de volta o que aportou, para não deixar "dívida fantasma".
- Rendimento calculado como `current_amount - initial_amount`.

## Metas

- A data de conclusão é estimada pela taxa média de economia atual do usuário.

## Exclusões e auditoria

- No fluxo normal, excluir é **soft delete**: a linha é marcada e um registro entra em `activity_logs`.
- **Exclusão física só na tela `/historico`.**
- Toda ação (criar, editar, excluir) gera log com horário completo (HH:mm:ss).
- Excluir exige confirmação em duas etapas ("tem certeza?" e depois o aviso de que o saldo será alterado).

## Acesso, papéis e cadastro

- Papéis ficam em `public.user_roles` (`admin`, `user`) e são avaliados por `is_admin()` / `has_role()`. Privilégio nunca vem de metadata do usuário.
- **Cadastro exige código de acesso** válido, ativo, não expirado e com uso disponível, conferido pela RPC `validate_access_code`.
- Admin vê nome e e-mail de todos; **senha só aparece para contas de teste**.
- Admin pode excluir definitivamente ou desativar (bloquear acesso) com confirmação em duas etapas e logout global; o usuário desativado cai numa tela de aviso.
- Contas de teste têm expiração em dias e são apagadas por cron.
- **Heartbeat de sessão a cada 5 s**: se o usuário foi removido ou a sessão revogada, o token local é limpo e a tela recarrega para o login.

## Assinatura

- Planos: Básico R$ 59,90 mensal, Essencial R$ 39,90 trimestral, Premium R$ 29,90 semestral.
- Trial automático de 7 dias no cadastro.
- A liberação é decidida por `has_active_access(user_id)`: admin, `access_via_bypass = true`,
  `subscription_status = 'active'` dentro do prazo, ou `trial` dentro do prazo.
- Sem acesso ativo, qualquer rota protegida redireciona para `/checkout`.
- O checkout atual é simulado: nenhum provedor de pagamento real está conectado.

## Interface e experiência

- Interface toda em português do Brasil.
- Modo privacidade mascara valores monetários, persistido em `localStorage`.
- Modo simplificado esconde recursos avançados do menu.
- Onboarding interativo de 15 passos na primeira visita, com reinício pela sidebar.
- Badges por sequência de uso, volume de lançamentos e metas.
- Projeção de fim de mês: média dos últimos 3 meses de gastos + despesas fixas pendentes + estimativa diária configurável pelo usuário.

## IA

- A análise usa `google/gemini-3-flash-preview` e devolve 3 a 6 insights classificados como
  positivo, atenção ou alerta.
- O texto de estilo de vida que o usuário escreve em `/configuracoes` entra no prompt de sistema,
  para que a IA contextualize alertas (ex.: não alertar gasto com educação se ele tem filhos).
- O resultado fica em cache no `localStorage` por 1 hora.
