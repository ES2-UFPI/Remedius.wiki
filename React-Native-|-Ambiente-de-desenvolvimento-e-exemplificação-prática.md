![](https://upload.wikimedia.org/wikipedia/commons/1/18/React_Native_Logo.png)
> Alternativa de [vídeo](https://youtu.be/wEi0P2_7ElQ) para este tutorial.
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

# Projeto com Persistência e Comunicação com Servidor

A persistência em servidor permite que os dados sejam armazenados remotamente, diferente da persistência local, possibilitando que os dados sejam acessados de diferentes dispositivos e permaneçam seguros mesmo se o aplicativo for desinstalado. O React Native também possibilita a comunicação com o servidor de maneira fácil e eficiente, como poderemos ver ao longo dos próximos passos deste tutorial.

Para simular um servidor, faremos o uso da biblioteca **json-server**, que simula uma instância de servidor a partir de um arquivo JSON. Podemos instalar esta biblioteca da seguinte forma:

    npm install -g json-server

Depois disso, crie um arquivo **db.json** na raiz do seu projeto React Native, pois ele deve poder ser acessado pelo código index da aplicação. No arquivo db.json, defina a estrutura inicial dos dados:

    {
      "dados": []
    }

No exemplo, iniciamos o arquivo JSON com o campo "dados", que definirá um ENDPOINT para a API da instância do servidor.
Isso criará automaticamente endpoints para:

* GET /dados (listar todas as notas)
* POST /dados (criar nova nota)
* DELETE /dados/:id (deletar uma nota)
* PUT /dados/:id (atualizar uma nota)

Feito isto, podemos agora iniciar o nosso servidor com o seguinte código, escutando na porta 3000:

    json-server --watch db.json --port 3000

## Scripts Fake server

Rode o script para criar os medicamentos falsos

    `npm run generate-fake`

Rode o script para criar a api

     `npm run fake-api`

## Integrando com o React Native
O ponto mais importante agora é entender como nosso app vai se comunicar com o servidor. Definimos uma constante com a URL da API no código da nossa aplicação:

     const API_URL = 'http://localhost:3000/dados';

> 🚨 Atenção: Se estiver testando em um dispositivo físico, substitua 'localhost' pelo IP da sua máquina na rede local (ex: 192.168.1.5);

Esta constante será utilizada para acessar e modificar diretamente os dados do nosso servidor simulado. Abaixo, um exemplo prático de interface que Salva, Recupera e Deleta notas de um servidor.

Código: [Persistência e Comunicação com Servidor](https://pastebin.com/573z3kcN)

## Fluxo de Dados
Vamos entender como os dados fluem no nosso app de exemplo:

### Carregamento Inicial

Quando o app abre, fazemos uma requisição GET para buscar todas as notas

Os dados são armazenados no estado do React usando useState

Exibimos um loading enquanto os dados carregam



### Salvando Notas

Usuário digita o texto
Ao pressionar "Salvar", enviamos uma requisição POST

O servidor gera um ID único automaticamente

Recarregamos a lista para mostrar a nova nota

### Deletando Notas

Ao pressionar "Deletar", enviamos uma requisição DELETE

A nota é removida do servidor

Atualizamos a lista localmente

# Dicas e Boas Práticas

## Organização do Código

Use uma estrutura de pastas consistente

Separe componentes lógicos de componentes de apresentação

Mantenha componentes pequenos e reutilizáveis

## Performance

Use React.memo() para componentes que renderizam frequentemente

Evite loops em renderizações

Otimize imagens antes de usar

## Estilo

Use StyleSheet.create() em vez de objetos de estilo inline

Mantenha estilos próximos aos componentes

Use constantes para cores e medidas comuns

# Recursos Adicionais

[Documentação oficial do React Native](https://reactnative.dev/docs/getting-started)

[Documentação do Expo](https://docs.expo.dev/)

[React Navigation](https://reactnavigation.org/)


# Conclusão
Este tutorial cobriu os fundamentos para começar com React Native. À medida que você se familiariza com estas ferramentas e conceitos, recomendamos que explore a documentação oficial e recursos da comunidade para aprofundar seu conhecimento. O React Native é visivelmente uma ferramenta poderosa para o desenvolvimento front-end de uma aplicação elegante, portável e simplificada, evidenciando o porquê escolhemos esta ferramenta para a implementação do software **Remedius**.