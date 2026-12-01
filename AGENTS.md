# Equilibra — regras para agentes de código

Estas regras são obrigatórias. Cada uma tem o motivo.

## Regras de negócio

1. **Nunca calcule saldo no cliente.** Altere saldo só pela RPC `update_account_balance(account_id, amount_change)`. Motivo: cálculo no navegador diverge do banco e cria saldos fantasma.
2. **Transferências atualizam os dois saldos mas nunca entram no total de receitas/despesas.** Motivo: inflariam o fluxo de caixa artificialmente.
3. **Parcelas (`installment_group_id`) afetam o saldo só na parcela do mês corrente.** Motivo: o usuário vê o impacto real de hoje.
4. **Exclusão no fluxo normal é soft delete + registro em `activity_logs`; exclusão física só em `/historico`.** Motivo: trilha de auditoria e recuperação.
5. **Só contas com `is_active = true` entram em saldo global e relatórios.** Motivo: conta desativada não é dinheiro disponível.
6. **Saldo "em conta" dos relatórios ignora caixinhas de investimento.** Motivo: o usuário quer saber o que pode gastar agora.
7. **Rendimentos de investimento aumentam a caixinha sem mexer no saldo bancário; depósito debita e retirada credita a conta.** Motivo: separar patrimônio de liquidez.
8. **Todo texto de interface em português do Brasil.** Motivo: o produto é brasileiro.

## Regras técnicas

9. **Datas sempre em fuso local, no formato `YYYY-MM-DD`.** Motivo: diferença de fuso desloca lançamentos de dia.
10. **Toda tabela nova em `public` precisa de RLS habilitada, políticas e `GRANT` explícito.** Motivo: sem política a tabela fica inacessível.
11. **Não edite arquivos gerados:** `src/integrations/supabase/client.ts`, `types.ts`, `previewAuthStorage.ts`, `.env`, `supabase/config.toml`. Motivo: são sobrescritos.
12. **Novas tabelas de aplicação guardam `user_id` como UUID puro ou referenciam `public.profiles`; só `profiles` e `user_roles` podem referenciar `auth.users(id)` com `ON DELETE CASCADE`.** Motivo: não interferir em tabelas gerenciadas.
13. **Privilégio vem de `public.user_roles` via `is_admin()` / `has_role()`; nunca de metadata do usuário.** Motivo: metadata é editável pelo próprio usuário.
14. **Chamadas de IA só em Edge Function pelo gateway da Lovable, nunca no navegador.** Motivo: a chave do gateway é secreta.
15. **Não adicione servidor próprio (Node, Python, Ruby) ao repositório.** Motivo: o backend é o Lovable Cloud.
16. **Migrações novas em `supabase/migrations/`; nunca edite uma migração aplicada.** Motivo: o histórico precisa ser reproduzível.
17. **Segredos server-side só via cofre do projeto (`Deno.env.get` no servidor); nunca em código de front-end.** Motivo: o bundle é público.
18. **Mantenha o `ErrorBoundary` global e os listeners de promessa não tratada.** Motivo: evitar tela em branco.
19. **Cores, gradientes e sombras vêm dos tokens de design do `index.css`; não fixe cores em componentes.** Motivo: theming e modo escuro.
20. **Antes de concluir, rode `npm run test` e confira o log de build.** Motivo: a verificação é o que autoriza dizer que funciona.

## Onde as regras moram

- Detalhes de negócio: [`docs/REGRAS-DE-NEGOCIO.md`](docs/REGRAS-DE-NEGOCIO.md)
- Schema completo: [`docs/MODELO-DADOS.md`](docs/MODELO-DADOS.md)
- Organização do código: [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md)
