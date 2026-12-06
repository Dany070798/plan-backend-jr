# Instalación de mi entorno

Fecha: 5 de diciembre de 2026

## Herramientas instaladas

- Windows con WSL2
- Ubuntu en WSL, VERSION 2
- Usuario de Linux: danny
- Git 2.53.0
- SDKMAN 5.24.0
- Java Eclipse Temurin 21.0.13.1+2
- Maven 3.10.2
- IntelliJ IDEA 2026.1

## Pasos realizados

1. Instalé WSL2 y Ubuntu con `wsl --install -d Ubuntu`.
2. Creé mi usuario de Linux y verifiqué Ubuntu con `wsl -l -v`.
3. Actualicé WSL con `wsl --update`.
4. Actualicé Ubuntu e instalé curl, wget, zip, unzip, Git y build-essential.
5. Creé la carpeta `~/proyectos` dentro de Ubuntu.
6. Configuré mi nombre, correo, rama principal `main` y `pull.rebase false` en Git.
7. Generé una llave SSH ed25519, la agregué a GitHub como "Laptop WSL" y verifiqué la conexión con `ssh -T git@github.com`.
8. Instalé SDKMAN, Java 21 Temurin y Maven.
9. Abrí el proyecto `hola-mundo` en IntelliJ desde `\\wsl.localhost\Ubuntu\home\danny\proyectos\hola-mundo`.
10. Configuré el SDK temurin-21 de WSL y el nivel de lenguaje 21 en IntelliJ.
11. Creé el repositorio `plan-backend-jr`, lo cloné por SSH e hice el primer commit.

## Verificación

- `wsl -l -v`: Ubuntu Running, VERSION 2.
- `git --version`: Git 2.53.0.
- `ssh -T git@github.com`: autenticación correcta como Dany070798.
- `sdk version`: SDKMAN 5.24.0.
- `java -version`: OpenJDK Temurin 21.0.13.1.
- `javac -version`: javac 21.0.13.1.
- `mvn -version`: Maven 3.10.2 con Java 21.
- `mvn package` en hola-mundo: BUILD SUCCESS.
- IntelliJ ejecutó App.java y mostró "Hola, soy Dany".

## Errores encontrados y solución

- Al pegar la llave SSH en GitHub, Ctrl+V no pegó nada. Volví a copiarla con `clip.exe < ~/.ssh/id_ed25519.pub`.
- Después de instalar Java con SDKMAN, `java` y `javac` no se encontraban y Maven pedía JAVA_HOME. Lo resolví reactivando SDKMAN con `source "$HOME/.sdkman/bin/sdkman-init.sh"`.
- `mvn package` falló porque el archetype viejo usaba JUnit 3.8.1, no compatible con Surefire actual. Actualicé JUnit a 4.13.2 en el pom.xml.
- IntelliJ no pudo compilar porque el proyecto quedó configurado para JVM target 5. Agregué `maven.compiler.release` con valor 21 al pom.xml.
- IntelliJ marcó "reached end of file while parsing" porque faltaba la llave de cierre de la clase en App.java. La agregué y el programa se ejecutó correctamente.
