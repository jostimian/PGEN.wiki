# Offical Documentation
## **1 Overview**
PGEN is a CLI tool for creating projects.
You can create templates for your future projects like this.
This file bellow is named python.toml
```toml
[options]
openTerminal = true
openFileExp = true

[this]
[[this.files]]
fileName = "Main.py"
filePath = "src"
fileContent = '''
print("Hello World")
'''

[[this.files]]
fileName = "README.md"
filePath = ""
fileContent = '''
### simple Project
generated in projectGeneratorCLI
'''

[[this.folders]]
folderName = "src"
parentFolder = ""

[[this.folders]]
folderName = "bin"
parentFolder = ""
```
And by running
```bash
pgen --fp /path/to/root/folder --l python
```
It will create a project in this structure
```bash
root
|----src
|    |--- Main.py
|----bin
|----README.md
```
## **2 Command Line Arguments**
### --fp
specifies folder path where the project will be generated.
### --l
specifies what generator file you want to use **[You don't need to add a .toml file extension at the end]**.
This CLI argument should be used with --fp
### --opt
This optional CLI argument will override the open terminal option in the generator file and can be used with the --fp argument. ``--opt False`` means don't open the terminal after the project is generated meanwhile ``--opt True`` means open the terminal after the project is generated.
### --ope 
This optional CLI argument will override the open file explorer option in the generator file and can be used with the --fp argument. ``--opt False`` means don't open the file explorer after the project is generated while ``--opt True`` means open the file explorer after the project is generated.
### --rg
This will read your generator file **[You need to add .toml file extension at the end]**
Example
```bash
pgen --rg generator.toml
```
### Examples
Reading generator file
```
pgen --rg generator.toml
```
Creating project [Overriding generator options]
```bash
pgen --fp path/to/root/folder --l generator --opt True --ope True
```
## **3 Generator File**
### options -> openTerminal
Specifies if the terminal will be open after the project is generated
**This can be overridden by ``--opt`` CLI argument**
### options -> openFileExp
Specifies if the file explorer will be open after the project is generated
**This can be overridden by ``--ope`` CLI argument**
### this -> files -> fileName
Name of the file that will be created
### this -> files -> filePath
Dir or folder where the file will be created
### this -> files -> fileContent
Code or text of the file that will be created
### this -> folder -> folderName
Name of the folder that will be created
## this -> folder -> parentFolder
Dir of folder where the folder will be created

