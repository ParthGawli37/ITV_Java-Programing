# Java practice programs

Small Java programs from learning the language, one topic in each. Most have comments that explain the idea.

## Topics

| Package in `src/` | What it covers |
|---|---|
| `java_basis` | Data types, operators, conditions, loops, strings, arrays, abstract classes and interfaces |
| `java_opps` | Methods, constructors, encapsulation, access modifiers, inheritance, variable scope, recursion |
| `algorithm` | Reverse a string, count characters and vowels, even or odd, largest number, search an array, swap numbers |
| `dataStructure` | List, Set and Map |
| `exception_Handle` | Exceptions |
| `iostream`, `fileHandling` | Reading and writing text, images and files |
| `generic`, `enums`, `wrapper`, `lambda`, `anonymus` | Generics, enums, wrapper classes, lambdas, anonymous classes |
| `regex`, `scanner`, `timestamp` | Regular expressions, keyboard input, dates and times |
| `copilot` | A small maths class with addition and factorial |

## Run a program

You need a JDK, version 17 or newer. There are no libraries to install.

```bash
git clone https://github.com/ParthGawli37/ITV_Java-Programing.git
cd ITV_Java-Programing
javac -encoding UTF-8 -d out src/*/*.java
java -cp out algorithm.ReverseString
```

For another program, change the last part to its package and class name, such as `java_basis.StringExample`. `AbstractExample`, `InterfaceExample` and `user` have no `main` method: other
programs use them.

Run from the project's main folder, because the file examples use `config.txt`, `log.txt`, `output.txt`, `image1.png`
and `image2.png` from there. `UserIPExample` and `FileManagement` wait for you to type.

In Eclipse, choose **File > Import > Existing Projects into Workspace**, then right-click a class and choose
**Run As > Java Application**. The project is set to Java 25 there. With an older JDK, change it under
**Properties > Java Compiler**.
