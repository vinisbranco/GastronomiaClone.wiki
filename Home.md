Welcome to the GastronomiaClone wiki!
04/09: <br/>
Importamos o projeto para o GitHub, mas a maquina não tinha Maven então não conseguimos configurar o Sonar. <br />
  `  1*`
    `2  cd Gastronomia`
    `3  ls`
    `4  mvn`
    `5  export`
    `6  export PATH="C:\Users\16200801\Downloads\apache-maven-3.5.4-bin":${PATH}`
    `7  mvn sonar:sonar   -Dsonar.host.url=http://localhost:9000   -Dsonar.login=51e1d2aacc532e6a9ccb41f7bd8f07e95598faa5`
    `8  export PATH="/c/Users/16200801/Downloads/apache-maven-3.5.4-bin/apache-maven-3.5.4/bin":${PATH}`
    `9  mvn sonar:sonar   -Dsonar.host.url=http://localhost:9000   -Dsonar.login=51e1d2aacc532e6a9ccb41f7bd8f07e95598faa5`
   `10  ls`
   `11  mvn test`
   `12  javac`
   `13  javac --version`
   `14  javac -version`
   `15  vi pom.xml`
   `16  java -version`
   `17  export`
   `18  export JAVA_HOME='/c/Program Files/Java/jdk1.8.0_151'`
   `19  mvn`
   `20  mvn test`
   `21  mvn sonar:sonar   -Dsonar.host.url=http://localhost:9000   -Dsonar.login=51e1d2aacc532e6a9ccb41f7bd8f07e95598faa5`
   `22  mvn sonar:sonar   -Dsonar.projectKey=vinisbranco_GastronomiaClone   -Dsonar.organization=vinisbranco-github   -Dsonar.host.url=https://sonarcloud.io   -Dsonar.login=51e1d2aacc532e6a9ccb41f7bd8f07e95598faa5`
   `23  history` <br/>
51e1d2aacc532e6a9ccb41f7bd8f07e95598faa5

---------------------------------------------------------------------

Configuração do Projeto (no Eclipse)<br/>

1. Pull from git
2. Botão direito no projeto -> Configure -> Convert to Maven Project
3. Botão direito no projeto -> Maven -> Download Sources
4. Window -> Preferences -> Java -> Installed JREs -> Search: Selecionar JDK e aplicar (Apply)
5. Botão direito no projeto -> Run As -> Maven build -> Goals: clean package

Pronto! Agora, dentro da pasta target/ haverá um .war, que deverá ser deployado em um servidor HTTP como o Tomcat.

---------------------------------------------------------------------

Configuração do Tomcat

1. https://tomcat.apache.org/download-90.cgi -> Binary Distributions -> Core
2. Colocar .war na pasta webapps/ do Tomcat (descompactado)
3. Setar JAVA_HOME para a JRE com o comando: set JAVA_HOME=<caminho_da_jre>
(no caso: set JAVA_HOME=C:\Program Files\Java\jre1.8.0_151)
4. Configurar usuário e senha no arquivo conf/tomcat-users.xml do Tomcat (pasta conf/ e arquivo tomcat-users.xml):

Adicionar:

 ` <user username="admin" password="password" roles="manager-gui,admin-gui"/>`

  embaixo de:

  `<tomcat-users xmlns="http://tomcat.apache.org/xml"`
              `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
              `xsi:schemaLocation="http://tomcat.apache.org/xml tomcat-users.xsd"`
              `version="1.0">`
              
  resultando em:

 ` <tomcat-users xmlns="http://tomcat.apache.org/xml"`
              `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
              `xsi:schemaLocation="http://tomcat.apache.org/xml tomcat-users.xsd"`
              `version="1.0">`

  `<user username="admin" password="password" roles="manager-gui,admin-gui"/>`

5. Ir para a pasta bin/ do Tomcat via cmd e rodar o servidor com o comando: startup

Pronto! Agora é só acessar o servidor pelo browser na rota localhost:8080/, clicar em Manager App, informar o usuário "admin" e a senha "password", e clicar no app com o nome do .war, na seção Applications.

---------------------------------------------------------------------

Comando para configurar a senha do usuário root do mysql de acordo com o esperado pela aplicação:

  `mysqladmin -u root password 'senha'`
