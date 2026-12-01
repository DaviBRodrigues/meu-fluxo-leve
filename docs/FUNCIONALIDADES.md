# Funcionalidades por tela

## `/auth` — Login e cadastro
Login por e-mail e senha, cadastro com código de acesso obrigatório, recuperação de senha.
No cadastro, o trial de 7 dias é iniciado automaticamente.

## `/` — Dashboard
Abas **Visão geral**, **Análise** e **Conquistas**.
- Destaque de saldo total no topo, com contagem animada.
- Ações rápidas: nova receita (verde), nova despesa (vermelho), transferência.
- Cards de receitas, despesas e saldo do mês.
- Orçamentos com barra de progresso colorida por saúde do gasto.
- Projeção de fim de mês.
- Tracker de parcelas ativas.
- Insights de IA com cache de 1 hora.
- Badges de gamificação (sequência, volume de lançamentos, metas).
- Lista de transações agrupada por data relativa (Hoje, Ontem, ...) e modo compacto.

## `/transacoes` — Transações
Receitas e despesas unificadas, com filtro por tipo, período, categoria, conta e busca.
- **Novo lançamento**: formulário com feedback de cor verde/vermelho, fonte de calculadora,
  entrada decimal, sugestão de categoria pelo histórico, recorrência, parcelamento e
  "Salvar e adicionar outra" para lançar em sequência.
- **Lançar em lote**: planilha com conta, data e tipo definidos uma vez e várias linhas de
  descrição, categoria e valor, com total e gravação em bloco.
- **Transferência** entre contas.
- Seleção múltipla com ações em massa, duplicação de lançamento e edição.
- Modo compacto persistido em `localStorage`.
- `/receitas` e `/despesas` só redirecionam para cá com o tipo já filtrado.

## `/contas` — Contas
Cadastro de contas (corrente, poupança, cartão, dinheiro, investimento) com cor e ícone,
ativação/desativação, edição de saldo e **"Recalcular saldos"**, que re soma o histórico
completo da conta.

## `/investimentos` — Caixinhas
Caixinhas com categoria, meta, cor e observações.
- Depósito, retirada e registro de rendimento.
- "Já tenho guardado" para começar com saldo sem debitar conta.
- Rendimentos e aporte total por caixinha.
- Exclusão com escolha da conta que recebe de volta o que foi aportado.
- Histórico de movimentações com truncamento adequado e layout compacto no celular.

## `/orcamentos` — Orçamentos
Meta de gasto por categoria, mês e ano, com consumo em tempo real e cor de alerta
(azul <70%, amarelo 70–80%, laranja 80–100%, vermelho >100%).

## `/metas` — Metas de economia
Meta com valor alvo, quanto já foi guardado, data alvo, cor e ícone.
A data de conclusão é estimada pela taxa média de economia do usuário.

## `/relatorios` — Relatórios
Gráficos por categoria e por conta, comparação de períodos, card **"Saldo em Conta"**
(líquido, ignorando caixinhas) e análise inteligente por IA.

## `/configuracoes` — Configurações
- Perfil, avatar (bucket `avatars`), tema e paleta personalizada, personalidade de layout.
- **Estilo de vida para a IA**: campo livre que contextualiza os insights.
- Modo simplificado, modo privacidade, gestão de códigos de acesso do próprio usuário.

## `/historico` — Histórico e auditoria
Registro completo de criar/editar/excluir com horário HH:mm:ss, filtro por entidade,
reabertura de item excluído e **exclusão definitiva** dos itens marcados.

## `/admin` — Administração
Somente para papel `admin`: listar e buscar usuários, criar conta de teste com expiração,
ativar/desativar, excluir definitivamente, ver e gerar códigos de acesso (com limite de uso e
validade) e marcar liberação manual de acesso.

## `/checkout` — Assinatura
Três planos (Básico R$ 59,90 mensal, Essencial R$ 39,90 trimestral, Premium R$ 29,90 semestral)
com liberação simulada pela function `activate-subscription`. Sem acesso ativo, o app inteiro
redireciona para cá.

## Transversais
- **Paleta de comandos** (Cmd/Ctrl+K) para navegar e agir.
- **Atalhos de teclado** com diálogo de ajuda.
- **Modo privacidade** mascara valores em toda a interface.
- **Onboarding** de 15 passos na primeira visita, reiniciável pela sidebar.
- **FAB no celular** para lançamento rápido.
- **Error boundary global** e tratamento de promessa não tratada, para nunca mostrar tela em branco.
