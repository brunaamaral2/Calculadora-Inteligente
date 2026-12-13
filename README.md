Calculadora Inteligente
- Funcionalidades
• Identificação do usuário: Solicita e armazena o nome do cliente para personalizar as mensagens exibidas.
• Entrada de valor: Recebe o valor informado pelo usuário.
• Seleção de pagamento: Permite escolher entre pagamento via débito ou parcelado.
• Cálculo automático de desconto:
	• Débito: Aplica um desconto fixo de R$ 20,00 sobre o valor do produto.
	• Parcelado: Mantém o valor integral do produto (desconto de R$ 0,00) e solicita a quantidade de parcelas desejada.

- Estrutura e Fluxo do Código
Dividido em etapas sequenciais:
1. Coleta de dados iniciais:
	• nome: Armazena o nome do usuário (str).
	• valor: Armazena o preço do produto (str, convertido posteriormente para float).
	• forma_pagamento: Armazena a opção escolhida ("débito" ou "parcelado").
2. Lógica condicional (if / elif):
	• Se forma_pagamento == "débito", subtrai 20.00 do valor total e exibe o preço à vista.
	• Se forma_pagamento == "parcelado", mantém o valor original (desconto_parcelado = 0.00) e prossegue para a definição de parcelas.
3. Definição de parcelas:
	• num_parcelas: Solicita ao usuário em quantas vezes deseja dividir a compra
