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
## Requisitos Não Funcionais

Este projeto utiliza uma mescla das arquiteturas **Cliente-Servidor**, **Repositório** e **Microsserviços** (aplicada exclusivamente ao módulo de pagamento). Essa combinação permite atender de forma eficaz aos seguintes requisitos não funcionais:

---

### RNF1 – O sistema deve ter profundidade de no máximo três (3) cliques

A arquitetura Cliente-Servidor promove uma clara separação entre as camadas de apresentação (front-end) e de lógica de negócios (back-end), permitindo que a equipe de desenvolvimento da interface se concentre exclusivamente na otimização da experiência do usuário. Isso viabiliza a criação de fluxos de navegação intuitivos e objetivos, facilitando o cumprimento deste requisito.

---

### RNF2 – O sistema deve usar criptografia no banco de dados para prevenir vazamentos

A arquitetura de Repositório centraliza o acesso ao banco de dados, o que facilita a aplicação de políticas de segurança e criptografia de forma consistente e eficiente. Essa centralização permite uma implementação mais robusta de técnicas de proteção contra vazamentos de dados sensíveis.

---

### RNF3 – O sistema deve ter atraso de resposta de no máximo dois (2) segundos

A arquitetura de Repositório proporciona um acesso rápido e eficiente aos dados, enquanto a arquitetura Cliente-Servidor permite que a lógica de negócio seja organizada de maneira a reduzir a complexidade das requisições. A combinação dessas arquiteturas contribui diretamente para manter o tempo de resposta dentro do limite estipulado.

---

### RNF4 – O sistema deve estar disponível 99,9% do tempo

A manutenção adequada do repositório central, aliada à estabilidade dos servidores na arquitetura Cliente-Servidor, oferece uma base confiável para o sistema. Com a adoção de boas práticas de infraestrutura e monitoramento, é possível garantir alta disponibilidade e minimizar o tempo de inatividade.

---

### RNF5 – O sistema deve acompanhar os requisitos da Lei Geral de Proteção de Dados (LGPD)

A centralização do acesso aos dados proporcionada pela arquitetura de Repositório facilita a aplicação de controles de privacidade, auditoria e consentimento exigidos pela LGPD. Isso permite uma governança mais eficaz sobre os dados pessoais armazenados, garantindo conformidade com a legislação.

---

### RNF6 – O sistema deve ser acessível e funcional em qualquer dispositivo ou sistema operacional amplamente utilizado

A arquitetura Cliente-Servidor permite que o sistema seja acessado via web, tornando-o compatível com diversos dispositivos amplamente utilizados, como smartphones, tablets e computadores, independentemente do sistema operacional.

---

### RNF7 – O sistema deve ser compatível com os principais métodos de pagamento atualmente utilizados

A separação do serviço de pagamento em um microserviço dedicado permite que ele seja integrado facilmente a diferentes APIs de pagamento. Cada integração pode ser feita dentro do seu próprio contexto sem impactar o restante da aplicação.

