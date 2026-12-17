# Minhas finanças

App pessoal de finanças em um único arquivo (`index.html`), feito para o celular e o computador.

- Cadastro de cartões com limite, dia de fechamento e dia de vencimento
- Compras parceladas: cada parcela cai sozinha na fatura certa (compras a partir do dia de fechamento vão para a fatura seguinte)
- Despesas e receitas da conta, inclusive fixas mensais (salário, aluguel, assinaturas)
- Valor de cada fatura por mês, com marcação de "paga" e limite disponível
- Painel com relatórios e gráfico de pizza de onde mais gastou
- Aba Mensal com o saldo previsto no fim de cada mês, a partir de um saldo inicial; o controle começa em janeiro de 2027

## Onde os dados ficam

- Aberto como artefato no Claude: os dados ficam na sua conta e sincronizam entre os aparelhos.
- Aberto direto (por exemplo pelo GitHub Pages): os dados ficam só no navegador daquele aparelho (localStorage).
