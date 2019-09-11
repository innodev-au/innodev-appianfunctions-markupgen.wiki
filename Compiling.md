If you'd like to modify the source code and compile the project:

1. Import the source code as a Maven project into your IDE. 
1. In order for the project to compile, you will need to copy Appian JAR files to the _internalRepoOnly_ folder. You will need to grab them from a local Appian installation, not a cloud installation. Due to licensing restrictions, these files can't be added to this public repository.
1. Edit the POM.xml file to set the right _Appian compile version_ to properly reference the Appian libraries.