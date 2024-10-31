# Visão Geral

## Organização Arquitetural

O **Remedius** é uma aplicação projetada para auxiliar pacientes e profissionais de saúde na gestão de medicações, com uma arquitetura organizada em camadas para assegurar uma clara separação de responsabilidades e facilitar a manutenção e a escalabilidade. A estrutura é dividida em três camadas principais:

- **Interface do Usuário (UI)**: Onde ocorre a interação direta com o usuário, responsável pela exibição de dados e captura de inputs, sendo acessível em dispositivos móveis e navegadores.
- **Lógica de Negócio**: Núcleo do sistema, que processa e valida as operações relacionadas às medicações, alertas e notificações, além de gerenciar as regras de segurança.
- **Persistência de Dados**: Camada de banco de dados, que armazena informações dos usuários, registros de medicações, histórico de uso e configurações de notificações.

## Padrão Arquitetural

O sistema adota o padrão **MVC** (Model-View-Controller), no qual a **Interface do Usuário (View)** interage com o **Controller (Lógica de Negócio)**, que processa os dados e os atualiza no **Model (Persistência de Dados)**. Essa estrutura permite o desenvolvimento, a manutenção e a escalabilidade de cada componente de forma isolada.

## Comunicação entre Módulos

Os módulos do Remedius comunicam-se principalmente por meio de **APIs RESTful**. Essa abordagem permite que a Interface do Usuário envie requisições à Lógica de Negócio e receba respostas de maneira independente, desacoplando as camadas e simplificando a escalabilidade do sistema.

#### Model (Modelo - Persistência de Dados):

O **Model** representa a camada de dados e persistência do sistema. Ele armazena e recupera as informações do banco de dados, como dados de usuários, medicamentos, prescrições, histórico de uso e configurações de notificações.

No contexto do Remedius, o Model é implementado por meio de um banco de dados **PostgreSQL**, para dados estruturados. Todas as atualizações, inserções e consultas ao banco de dados são realizadas nesta camada, e o Controller interage diretamente com o Model para enviar e buscar dados.

#### View (Visão - Interface do Usuário):

A **View** é responsável pela interface do usuário, exibindo dados e capturando interações dos usuários (pacientes e profissionais de saúde). No Remedius, a View é desenvolvida em **React Native** para fornecer uma experiência multiplataforma em dispositivos móveis e navegadores.

A View não possui lógica de negócios; sua responsabilidade é apenas exibir as informações e enviar comandos para o Controller. Assim, qualquer operação solicitada pelo usuário, como registrar uma nova medicação ou consultar o histórico, é direcionada ao Controller.

#### Controller (Controlador - Lógica de Negócio):

O **Controller** é o núcleo da lógica de negócio. Ele processa as interações que chegam da View, aplica as regras do sistema, valida dados e decide como responder. No Remedius, o Controller é implementado com o uso do **Spring Boot (Java)** para gerenciar a lógica e as APIs.

Algumas funções do Controller no Remedius incluem:

- **Processar o cadastro de uma medicação**: Recebe as informações do usuário pela View, valida os dados, e envia-os ao Model para serem armazenados.
- **Gerar alertas de estoque baixo**: Monitora a quantidade de medicamentos e aciona o módulo de notificações se necessário.
- **Aplicar lógica de conflitos de alergia**: Ao registrar uma nova medicação, o Controller verifica a existência de alergias cadastradas e previne possíveis conflitos.

Para o módulo de notificações, utiliza-se um sistema de **mensagens assíncronas**, via **Firebase Cloud Messaging**, para garantir que alarmes e lembretes sejam entregues no horário correto sem impactar outras operações do sistema.

## Integrações e Componentes Externos

- **Firebase Authentication**: Utilizado para autenticar usuários na plataforma de forma segura.
- **Firebase Cloud Messaging**: Responsável pelo envio de notificações e alertas em tempo real.
- **APIs RESTful**: Interface principal de comunicação entre as camadas de Interface do Usuário, Lógica de Negócio e Persistência de Dados.

## Tecnologias Adotadas

- **Frontend**: Desenvolvido em **React Native**, que permite acesso multiplataforma em dispositivos móveis e navegadores modernos.
- **Backend**: Construído em **Java com Spring Boot** para a criação das APIs que suportam a comunicação com a Interface do Usuário e o gerenciamento dos dados do sistema.
- **Banco de Dados**: **PostgreSQL** para dados relacionais.
- **Notificações e Agendamento**: **Firebase Cloud Messaging** para notificações e funcionalidades do Spring Boot para tarefas assíncronas, como agendamento de lembretes de medicações.
