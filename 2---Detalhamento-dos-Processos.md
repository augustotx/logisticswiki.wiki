## Atendimento
## Solicitar entregra
Dados de entrada:	Dados do cliente
Detalhamento do passo a passo da tarefa:
  - O cliente informa seus dados de localização.
  - O cliente solicita itens e uma entrega

Dados de saída:	As expecificações dos itens desejados

###	Verificar com o armazém
Dados de entrada:	Expecificações dos items desejados pelo cliente.
Detalhamento do passo a passo da tarefa:
  - O gerente monta uma lista com os items que o cliente deseja.
  - O gerente envia a lista para os trabalhadores do armazém.

Dados de saída:	Uma lista expecificando os items desejados.

###	Consultar inventario
Dados de entrada:	Uma lista com os itens solicitados pelo cliente
Detalhamento do passo a passo da tarefa:
  - Os trabalhadores do armazém procuram os itens da lista no inventario do armazém.
  - Os trabalhadores enviam um relatório ao gerente

Dados de saída:	O relatório.

### Verificar disponibilidade no sistema
Dados de entrada:	Relatorio dos trabalhadores do armazém
Detalhamento do passo a passo da tarefa:
  - O gerente verifica o relatório do armazém
  - O gerente atualiza o sistema conforme o relatório

Dados de saída:	Atualização do gerente.

###	Informar falta de itens
Dados de entrada	Atualização do gerente
Detalhamento do passo a passo da tarefa:
  - O sistema é atualizado com a falta de itens.
  - O gerente prepara um relatório de falta de items para o cliente

Dados de saída:	Relatório de falta de itens.

###	Atualizar sistema com informações do pedido.
Dados de entrada:	Atualização do gerente
Detalhamento do passo a passo da tarefa:
  - O sistema é atualizado conforme as informações do pedido.
  - O gerente prepara um relatório de confirmação de pedido ao cliente.

Dados de saída:	Relatório de confirmação de pedido.

### Atualizar cliente
Dados de entrada:	Relatório de confirmação de pedido / Relatório de falta de items
Detalhamento do passo a passo da tarefa:
- O gerente envia o relatório montado ao cliente.

Dados de saída:	O relatório.

###	Recebe a resposta
Dados de entrada:	Relatorio do gerente
Detalhamento do passo a passo da tarefa:
  - O cliente recebe o relatório do gerente.
  - Se os itens não constam no armazém o cliente encerra o contato.
  - Se a intrega foi marcada o cliente aguarda.

Dados de saída:	Nenhum.
## Entrega
###	Carregar caminhão
Dados de entrada:	Items solicitados pelo cliente
Detalhamento do passo a passo da tarefa:
  - Os trabalhadores do armazém carregam o veículo.
  - Os trabalhadores do armazém informam o entregador que o veículo foi carregado.

Dados de saída:	Confirmação de carregamento.

### Verificar refrigeração do veículo
Dados de entrada:	Confirmação de carregamento do veículo.
Detalhamento do passo a passo da tarefa:
  - O entregador verifica se o sistema de refrigerção do veiculo está em ordem.
  - O entregador notifica os trabalhadores que está saindo para a entregra ou que o sistema de refrigeração não está funcionando.

Dados de saída:	Notificação.

### Informar a gerência para trocar de veiculo
Dados de entrada:	Notificação do entregador.
Detalhamento do passo a passo da tarefa:
  - Os trabalhadores recebem a notificação que o veiculo esta com defeito, e se mobilizam para a troca de veiculo.

Dados de saída:	Nenhum.

### Enviar veículo para conserto
Dados de entrada:	nenhum.
Detalhamento do passo a passo da tarefa:
- O Veículo defeituoso é enviado para o conserto.

Dados de saída:	nenhum.

### Transportar items para o cliente
Dados de entrada:	Notificação do entregador.
Detalhamento do passo a passo da tarefa:
  - Após verificar que o sistema de refrigeração está funcionando o entregador sai para a entrega.

Dados de saída:	nenhum.

###	Confirmar entrega
Dados de entrada:	Nenhum.
Detalhamento do passo a passo da tarefa:
  - O entregador  envia uma confirmação ao gerente informando que chegou ao local de entrega.
  - O entregador envia a solicitação de pagamento ao cliente.

Dados de saída:	Confirmação de chegada e solicitação de pagamento.

###	Guardar relatório no sistema
Dados de entrada:	Confirmação de chegada do entregador
Detalhamento do passo a passo da tarefa:
  - O gerente arquiva o relatorio da entrega no sistema.

Dados de saída:	Nenhum.

###	Efetuar pagamento
Dados de entrada:	Solicitação de pagamento do entregador.
Detalhamento do passo a passo da tarefa:
- O cliente inicia o processo de pagamento

Dados de saída:	Nenhum.
## Pagamento
### Verificar entrega
Dados de entrada:	A entrega.
Detalhamento do passo a passo da tarefa:
  - O cliente verifica se a entrega está de acordo com o que foi pedido.
  - Caso não esteja de acordo o cliente emite uma solitação de devoulção caso contrário ele continua com o processo de pagamento.

Dados de saída:	Aviso de devolução / nenhum.

# Efetuar pagamento
Dados de entrada:	Nenhum.
Detalhamento do passo a passo da tarefa:
  - O cliente efetua o pagamento
  - Os dados do pagamento são enviados ao gerente .

Dados de saída:	Dados do pagamento

### Solicitar devolução
Dados de entrada:	Aviso de devolução.
Detalhamento do passo a passo da tarefa:
  - É emitida uma solicitação de devoulção para o gerente

Dados de saída:	Solicitação de devolução

###	Confirmar no sistema
Dados de entrada:	Solicitação de devolução / Dados do pagamento.
Detalhamento do passo a passo da tarefa:
  - Caso a entrada sejam os dados do pagamento o gerente confirma no sistema que o pagamento foi efetuado.
  - Caso a entrada seja a solicitação de devolução o gerente a coloca no sistema para iniciar o processo de logística reversa.

Dados de saída:	Nenhum.
## Retorno
###	Solicitar retorno
Dados de entrada:	Solicitação de devolução do cliente
Detalhamento do passo a passo da tarefa:
  - O gerente envia instruções para que o entregador retorne a entrega para o armazém

Dados de saída:	Instruções de retorno.

###	Retornar itens ao armazém
Dados de entrada:	Instruções de retorno.
Detalhamento do passo a passo da tarefa:
  - O entregador retorna ao armazém e emite um relatorio de entrega, para que os trabalhadores guiardem os itens corretamente e para que o gerente saiba que entrega voltou.

Dados de saída:	Relatorio de entrega.

###	Guardar itens no armazém
Dados de entrada:	Relatório de entrega
Detalhamento do passo a passo da tarefa:
  - Os trabalhadores do armazém guardam os itens da entrega mal sucedida nas suas respectivos lugares e emitem um relatório de armazenamento.

Dados de saída:	Relatório de armazenamento.

###	Confirmar retorno no sistema
Dados de entrada:	Relatório de entrega.
Detalhamento do passo a passo da tarefa:
  - O gerente é notificado que a entrega retornou ao armazém, atualiza o sistema e aguarda o relatório de armazenamento.

Dados de saída:	Nenhum.

###	Confirmar armazenamento no sistema
Dados de entrada:	Relatório de armazenamento
Detalhamento do passo a passo da tarefa:
  - O gerente é notificado que os itens foram armazenados e atualiza o sistema.

Dados de saída:	Nenhum.
