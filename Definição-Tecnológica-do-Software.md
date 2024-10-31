# Definição Tecnológica do Remedius

O desenvolvimento do sistema Remedius adotará tecnologias e frameworks modernos para atender às necessidades de acessibilidade multiplataforma, alta performance, segurança e escalabilidade. Abaixo estão as principais escolhas tecnológicas, juntamente com as motivações para cada uma:

## 1. Linguagem de Programação e Frameworks
- **Backend**: **Java com Spring Boot**. A escolha do Spring Boot é motivada pela sua robustez no desenvolvimento de APIs RESTful e pela facilidade de integração com bancos de dados. Além disso, o Spring Boot oferece suporte para injeção de dependência e módulos de segurança, que são importantes para a lógica de negócios e a autenticação de usuários no Remedius.
- **Frontend**: **React Native (JavaScript)**. Este framework foi selecionado para o desenvolvimento da interface do usuário devido à sua capacidade de desenvolver aplicativos multiplataforma com uma única base de código, possibilitando o uso em dispositivos móveis e navegadores. O React Native permite uma experiência de usuário fluida e é amplamente utilizado para aplicações que exigem interfaces responsivas.
- ***

## 2. Banco de Dados
- **PostgreSQL (SQL)**: Utilizado para a persistência de dados estruturados, o PostgreSQL foi escolhido por ser um banco de dados relacional confiável e escalável. Ele suporta operações complexas e grandes volumes de dados, o que é essencial para armazenar informações como registros de usuários, dados de medicamentos, histórico de uso e configurações de notificações.

## 3. Autenticação e Notificações
- **Firebase Authentication**: Implementado para autenticação segura dos usuários. O Firebase Authentication oferece uma forma ágil e robusta de autenticar usuários e integra-se facilmente com o frontend desenvolvido em React Native.
- **Firebase Cloud Messaging (FCM)**: Usado para envio de notificações e alarmes em tempo real. O FCM permite que o Remedius envie lembretes automáticos de administração de medicamentos e alertas sobre níveis baixos de estoque, assegurando que os usuários recebam notificações em horários específicos.

