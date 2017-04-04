[<Zpět](home)

Pro kompilaci je potřeba mít nainstalován [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) a [Apache Ant](https://ant.apache.org/). 
Pro stahování balíků se automaticky spustí [Apache Ivy](https://ivy.apache.org/), který je případně stažen pomocí Antu. 

V Ubuntu pro instalaci všech potřebných programů zadejte:
```
sudo apt-get install default-jdk ant
```
Tím si stáhnete všechny potřebné programy.

## Stažení

Nejdříve naklonujte repozitář do svého lokálního adresáře pomocí 
```
git clone https://github.com/petrm97/totp
``` 
nebo celý repozitář stáhněte z hlavního stránky jako `.zip` soubor.
Repozitář obsahuje submodul [Material Design Icons](https://github.com/google/material-design-icons), který je volitelný a je využíván klientskou aplikací.
Pro stažení submodulu použijte
```
git submodule update --init
```

## Kompilace
Pro vytvoření obou JAR souborů zadejte
```
ant jar
```

Poté se ve složce `/build/jar` objeví spustitelné JAR soubory.

Pro vytvoření `.class` souborů stačí zadat
```
ant compile
```

Pro zobrazení všech možností zadejte
```
ant -p
```