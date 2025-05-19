## Modelo de arquitetura
Um dos padrões de arquitetura ideais para o projeto é o de cliente-servidor, pois é
crucial que os serviços fornecidos pelo sistema sejam acessíveis de qualquer lugar. Além
disso, trata-se de uma aplicação web, que majoritariamente utiliza esse tipo de
arquitetura.
Outro padrão de coerente com o projeto é o de arquitetura de repositório. A
necessidade de comunicação e de atualizações em tempo real entre diversos setores para
o leno funcionamento do sistema, torna interessante a ideia de um repositório central que
armazene informações e as distribua para as partes envolvidas nos processos.
Por ultimo, para o sistema de pagamento, utilizaremos a arquitetura de micro serviços,
que se conectará com API’s de pagamento externas, tornando o sistema mais flexível
para a adoção de novas tecnologias de pagamento.
## Projeto de arquitetura
![image](https://github.com/user-attachments/assets/08180b68-43ad-4ed7-abd7-588051cc2207)

