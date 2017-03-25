Pro kompilaci je potřeba mít nainstalován [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) a [Apache Ant](https://ant.apache.org/). 
Pro stahování balíků se automaticky spustí [Apache Ivy](https://ivy.apache.org/), který je případně stažen pomocí Antu. 

Pro vytvoření JAR souborů zadejte:
```
ant jar
```

Poté se ve složce `/build/jar` objeví spustitelné JAR soubory.

Pro vytvoření `.class` souborů stačí zadat:
```
ant compile
```