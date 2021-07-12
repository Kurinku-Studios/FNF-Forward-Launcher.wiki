# Building Jar

FNF-Forward-Launcher is built within Java, meaning that the compiled output is a .jar file, this is then compiled with JPackage to build a .exe, .msi, etc. 

To build a .jar file there is a long way and a automatic one click solution. 

## Building with Intelij (One click solution)

The project is developed within Intelij and therefore we have built scripts to help with development and therefore you can use these scripts yourself to compile the code for yourself. 

### Requirements

- Jetbrains: Intelij (from 2021 or later - older versions may work however were never tested)
- Java Development Kit 16 (or later - Intelij will provide you with one if you wish)
- This project cloned to your PC (this can be done though Intelij version control)

### Compiling

1) Open the project within Intelij
2) near the top left you should see a "play" and "bug" button, on the left of the "play" button should be a drop down box
3) select that box and select "jar"
4) hit the "play" button
5) if all goes well, you will have a .jar file within the following folder

``<Project root>/target/lib/``

## Building without Intelij (manual process)

If you choose to use another IDE or just want to compile on your own PC then we have a manual method too

### Requirements

- Java Development Kit 16 (or newer)
- Maven (Windows users: make sure that the mvn path is set in enviroment)
- This project cloned to your PC

### Compiling

1) Open CMD (or similar) to the root of the project
2) Run the following command ``mvn clean package``
3) If all went right then you should have a compiled .jar file in the following directory

``<Project root>/target/lib/``