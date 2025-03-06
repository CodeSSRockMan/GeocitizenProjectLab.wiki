# Step by step guide:

## Summary of the tools required for the project:

- Git: Version control system for managing source code.

- Maven: Build and project management tool, primarily for Java.

- Java Runtime Environment (JRE) and Java Development Kit (JDK): Runtime environment and development kit for Java applications.

- Node.js: Runtime environment for JavaScript, essential for frontend development.

- npm: Package manager for Node.js, used to install JavaScript libraries and tools.

- Python 3: Programming language used for scripts and development tools.

- OpenJDK 8 and 11: Open-source implementations of the Java Development Kit, versions 8 and 11.

## Installing the tools:
```
sudo apt install -y git maven default-jre default-jdk nodejs npm
sudo apt update && sudo apt install python3 python3-distutils -y
```
These commands install essential development tools, including Git, Maven, Java (JRE and JDK), Node.js, npm, Python 3, and related utilities. These tools set up the environment for both backend and frontend development. The process involves updating the package list and ensuring all necessary software is installed and ready for use. This prepares the system for building and managing projects efficiently.

## Verify the installed versions:
```
python --version
node -v
npm -v
git --version
mvn -v
java --version
```
## Changes to do:
1.- Remove the legacy java repository because it's outdated. Use the following command:
```
sudo add-apt-repository --remove ppa:webupd8team/java
sudo apt update
```
2.- Install aditional Java versions
```
sudo apt update
sudo apt install -y openjdk-8-jdk openjdk-11-jdk
update-alternatives --list java
```
These commands update the system and install OpenJDK 8 and 11

3.- Configure the java version
```
sudo update-alternatives --config java
```
This command lists installed Java versions and allows you to choose the default one. This ensures the java command runs the correct version.



