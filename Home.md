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
5. Botão direito no projeto -> Maven build

Pronto! Agora, dentro da pasta target/ haverá um .war, que deverá ser deployado em um servidor HTTP como o Tomcat.