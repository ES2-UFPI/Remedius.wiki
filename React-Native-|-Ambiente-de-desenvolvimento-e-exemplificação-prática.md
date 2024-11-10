![](https://upload.wikimedia.org/wikipedia/commons/1/18/React_Native_Logo.png)
> Alternativa de [vídeo](https://www.youtube.com/watch?v=wEi0P2_7ElQ) para este tutorial.
# Introdução

O React Native é um framework de desenvolvimento móvel criado pelo Facebook que permite criar aplicativos nativos para iOS e Android usando JavaScript e React. Este tutorial irá guiá-lo através do processo de configuração do ambiente e criação do seu primeiro aplicativo.
## Pré-requisitos
Antes de começar, você precisará ter familiaridade básica com:

* JavaScript
* React
* Terminal/Linha de comando

# Instalação do Ambiente
## 1. Node.js

Acesse [nodejs.org](https://nodejs.org/);

Baixe a versão LTS (Recomendado), por meio da sua ferramenta de preferência;

Execute o instalador;

Verifique a instalação:

    node -v

    npm -v

O Node.js é essencial para a execução de aplicações em JavaScript fora dos servidores WEB. Nesse sentido, as ferramentas **React Native** e **Expo** têm seu acesso possibilitado mediante a instalação deste arcabouço.

## 2. Visual Studio Code

Acesse [code.visualstudio.com](https://code.visualstudio.com/);

Baixe e instale a versão para seu sistema operacional.

## 3. Expo/React Native

Devido à integração facilitada do Expo com o React Native e a disponibilidade direta de acesso a ambos por meio do **npx** (Node Package Executor), obtido por meio da instação do Node.js, não é necessário instalações adicionais.

O Expo também facilita a definição das dependências do projeto construído, exaurindo a necessidade de preparo de parametrizações para a construção do ambiente de desenvolvimento do React Native.

## 4. Expo Go (Para dispositivo físico móvel)

Instale o aplicativo [Expo Go](https://expo.dev/go):

[Android - Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent)

[iOS - App Store](https://apps.apple.com/app/expo-go/id982107779)

# Criando seu Primeiro Projeto
## 1. Criar novo projeto
Acesse a pasta de sua escolha, onde deseja salvar o projeto criado, e abra um terminal nesta pasta. Recomenda-se o próprio terminal do Visual Studio Code, para fins de praticidade.

Envie no terminal criado:

    npx create-expo-app@latest <Nome do Projeto>

Isto irá criar um projeto Expo padrão em React Native com o nome do projeto escolhido por você, no nosso caso, seria **Remedius**.

Aguarde a conclusão e confirmação de sucesso do Expo e, em seguida, acesse o diretório do projeto criado.

    cd <Nome do Projeto>

O Expo irá inicializar um projeto exemplo padrão, mas você pode resetá-lo com o uso do comando `npm run reset-project`. Este comando irá resetar a pasta **app**, movendo o código exemplo para a página **app-example**.

Após resetar o projeto, você pode desenvolver telas e funcionalidades utilizando os componentes do **React** e as funções do **JavaScript** como bem entender. Abaixo, um exemplo simples de tela interativa com o usuário. Você pode copiar e salvar este código no arquivo **index.tsx**, dentro da pasta **app** do seu projeto, pois este arquivo será executado ao fazer funcionar a aplicação.

[Código: Hello Remedius!](https://pastebin.com/svWbL76B)

Após isto, você pode executar o código de sua preferência por meio do comando:

    npx expo start

Quando você executa `npx expo start`, várias coisas acontecem:

### Metro Bundler

Inicia o Metro Bundler, que é o empacotador de JavaScript

Compila seu código JavaScript/TypeScript

Serve os assets (imagens, fontes, etc.)

Fornece hot reload durante o desenvolvimento

### Interface de Desenvolvimento
    Copy› Metro waiting on exp://192.168.1.100:19000
    › Press a | Open Android
    › Press i | Open iOS Simulator
    › Press w | Open web browser
    › Press r | Reload app
    › Press m | Toggle menu
    › Press ? | Show all commands

### QR Code

Gera um QR Code único para seu projeto: E contém a URL de desenvolvimento do seu app e Permite conexão com dispositivos físicos:

### Opções de Execução
**1. Usando Expo Go (Dispositivo Físico)**
#### Processo de Conexão:

**1. Instale o Expo Go**

Disponível na seção "Instalação do Ambiente", Tópico 4.

**2. No mesmo WiFi**:

Seu computador e celular devem estar na mesma rede WiFi
O QR Code gerado usará o IP local (exemplo: 192.168.1.100)

> Escaneie o QR Code:

Android: Use o próprio Expo Go

iOS: Use a câmera do iPhone

**3. Usando Tunnel** (quando na mesma rede não funciona):

     npx expo start --tunnel

Cria um túnel seguro via internet;

Funciona mesmo em redes diferentes;

Mais lento que a conexão local.

# Projeto com Persistência Local, utilizando AsyncStorage

AsyncStorage é uma solução de armazenamento local assíncrono, persistente e global para React Native. É similar ao localStorage do navegador, mas:

É assíncrono (usa Promises);

Armazena apenas strings;

É global para todo o aplicativo;

Tem capacidade de armazenamento maior que o localStorage;

## Instalação com o Expo

    expo install @react-native-async-storage/async-storage

O AsyncStorage faz uso de funções nativas que realizam operações básicas de Salvar, Recuperar e Deletar dados do armazenamento local.
Abaixo, uma exemplificação de código utilizando a função de persistência local, possibilitada por esta ferramenta.

Código: [Persistência Local](https://pastebin.com/Q1mWCJph)