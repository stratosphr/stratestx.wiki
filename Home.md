# **Stratest Installation Procedure**

***

## 1. Linux Systems
### Using Executable JAR File
1. Download and install JAVA SE Development Kit 1.8 from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
2. Download the stratest zip file from [here](https://github.com/stratosphr/stratest2/raw/master/stratest.zip) and extract it by issuing the following command in a terminal:
`unzip stratest.zip`
3. The extraction created two folders (`libs` and `resources`) as well as the executable JAR `stratest.jar`.
4. Stratest requires four arguments to work: the path to the event-B model, the path to the abstraction predicates file, the path to the relevance predicate file and a name for the folder which will contain the results. Examples of `.ebm` files (for the event-B model), `.ap` files (for the abstraction predicates file) and `.rp` (for the relevance predicate file) can be found in the `resources` folder.
5. Run StraTest by issuing the following commands in a terminal:
```
java -jar stratest.jar resources/eventb/EL/EL.ebm resources/eventb/EL/APs/ap0.ap resources/eventb/EL/RPs/rp0.rp resultsForEL
```
6. The results can be seen in the `resources/results/EL/resultsForEL` folder.

### Using Source Files
1. Download and install GIT by following the steps described [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).
2. Download and install ANT by following the steps described [here](http://ant.apache.org/manual/install.html#getBinary).
3. Clone the GIT repository for the stratest source code by issuing the following command in a terminal:

```
git clone https://github.com/stratosphr/stratest2.git .
```

4. All JAVA files constituting the source code can be found in the `src` folder.
5. Compile the stratest source code by issuing the following commands in the terminal:
```
ant -buildfile build.xml -Djdk.home.1.8="path/to/jdk1.8"
```
Note that `path/to/jdk1.8` must be replaced by the absolute path to your JDK1.8 installation folder.

6. Stratest requires four arguments to work: the path to the event-B model, the path to the abstraction predicates file, the path to the relevance predicate file and a name for the folder which will contain the results. Examples of `.ebm` files (for the event-B model), `.ap` files (for the abstraction predicates file) and `.rp` (for the relevance predicate file) can be found in the `resources` folder.
7. Run StraTest by issuing the following commands in a terminal:
```
java -jar stratest.jar resources/eventb/EL/EL.ebm resources/eventb/EL/APs/ap0.ap resources/eventb/EL/RPs/rp0.rp resultsForEL
```
8. The results can be seen in the `resources/results/EL/resultsForEL` folder.

***

## 2. Windows Systems
### Using Executable JAR File
1. Download and install JAVA SE Development Kit 1.8 from [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

_Coming soon._