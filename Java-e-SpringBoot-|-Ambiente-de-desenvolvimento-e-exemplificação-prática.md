# **Tutorial de Instalação e Configuração do Ambiente Java com Spring Boot e Eclipse**

Este tutorial apresenta uma passo a passo de como configurar o ambiente de desenvolvimento para projetos **Java** utilizando o **Spring Boot** e a **IDE Eclipse**.

---

## **Ferramentas Necessárias**
1. **Java Development Kit (JDK) 23**
2. **Framework Spring Boot**
3. **IDE Eclipse**

---

## **1. Instalando o Java Development Kit (JDK)**

### **Passo 1: Download da JDK**
- Acesse o site oficial do [JDK](https://www.oracle.com/java/technologies/javase-downloads.html).
- Baixe a versão **JDK 23** correspondente ao sistema operacional (neste caso, Windows).

### **Passo 2: Instalação da JDK**
1. Execute o instalador baixado.
2. Siga as etapas do assistente de instalação.
3. Finalize o processo clicando em **Finish**.

### **Passo 3: Configuração da Variável de Ambiente JAVA_HOME**
1. No Windows, abra o menu **Iniciar** e procure por **Editar variáveis de ambiente do sistema**.
2. Clique em **Variáveis de Ambiente**.
3. Em **Variáveis do Sistema**:
   - Clique em **Novo** e adicione:
     - Nome da variável: `JAVA_HOME`
     - Valor da variável: Caminho para a pasta de instalação da JDK (exemplo: `C:\Program Files\Java\jdk-23`).
4. Adicione `C:\Program Files\Java\jdk-23\bin` à variável `Path`.

---

## **2. Criando o Projeto Spring Boot**

### **Passo 1: Acessando o Spring Initializer**
- Abra o site [Spring Initializer](https://start.spring.io/).
- Configure o projeto com as seguintes opções:
  - **Linguagem**: Java
  - **Gerenciador de Dependências**: Maven
  - **Versão do Spring Boot**: 3.3.5
  - **Dependência**: `Spring Web`

### **Passo 2: Gerar o Projeto**
1. Clique em **Generate** para baixar o projeto como um arquivo `.zip`.
2. Extraia o conteúdo para uma pasta de sua escolha.

---

## **3. Instalando o docker**
O docker será utilizado para rodar o banco de dados Postgres sem precisar baixar imensos arquivos de configuração no computador

[Windows](https://www.docker.com/products/docker-desktop/)

[Linux](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)


## **4. Instalando o Eclipse**

### **Passo 1: Download do Eclipse**
- Acesse [Eclipse Downloads](https://www.eclipse.org/downloads/).
- Baixe a versão **Eclipse IDE for Enterprise Java and Web Developers** para Windows.

### **Passo 2: Instalação do Eclipse**
1. Execute o instalador.
2. Siga as instruções na tela para instalar.
3. Após a instalação, abra o Eclipse.

---

## **5. Importando o Projeto Spring Boot no Eclipse**

### **Passo 1: Abrir o Eclipse**
- Escolha o workspace padrão ou configure um personalizado.

### **Passo 2: Importar o Projeto**
1. No menu do Eclipse, clique em **File > Import**.
2. Selecione **Existing Maven Projects**.
3. Navegue até a pasta onde o projeto Spring Boot foi extraído.
4. Selecione-a.

---

## **6. Estrutura do Projeto Spring Boot**

Após importar o projeto, você verá a seguinte estrutura:

- **`src/main/java`**: Código-fonte Java.
- **`src/main/resources`**: Arquivos de configuração e recursos estáticos (HTML, CSS, JS).
- **`pom.xml`**: Arquivo de configuração do Maven, onde estão listadas as dependências do projeto.

---

## **7. Executando o Projeto**

1. Localize a classe principal no pacote `com.example.demo`.
2. Clique com o botão direito na classe e selecione **Run As > Java Application**.
3. O servidor Spring Boot será iniciado localmente na porta **8080**.

---

## **8. Criando um Controller no Spring Boot**

### **Passo 1: Criar uma Classe Controller**
1. No Eclipse, crie uma nova classe no pacote `com.example.demo`.
2. Nomeie a classe como `HelloWorldController` e insira o código abaixo:

```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloWorldController {
    @GetMapping("/")
    public String helloWorld() {
        return "Hello, World!";
    }
}```

### Passo 2: Testar a Aplicação
1. Abra um navegador e acesse http://localhost:8080/.
2. A resposta "Hello, World!" será exibida.

## **8. Conclusão**
Neste tutorial, configuramos um ambiente de desenvolvimento para Java com Spring Boot e Eclipse. Demonstramos o processo completo de instalação, configuração e execução de um projeto simples com um Controller funcional.

Esse ambiente está pronto para o desenvolvimento de aplicações maiores e mais complexas. Explore as possibilidades do Spring Boot e boas práticas no desenvolvimento Java!