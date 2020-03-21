## About
You must know C++ before coming here.

## PRO file
### i18n
```
TRANSLATIONS = languages/tr_en.ts \
               languages/tr_pt.ts
```

### Copy files to destination

Let's say that you want to copy translations files to the compiled directory
```
file_copies
 
COPIES += translations
translations.files = $$files(languages/*.*)
translations.path = $$OUT_PWD/languages
```

## QString

### QStringBuilder

``` cpp
include <QStringBuilder>
```

Now you can concat strings using "%"

## Resource Files

``` cpp
QString path = ":/resourceName/path/to/file";
QFile partFile(path % "part.tex");
if (partFile.open(QIODevice::ReadOnly)) {
...
}
partFile.close();
```

## XML Parsing
[Gimme Notes](https://gimmenotes.co.za/wp-content/uploads/2018/12/ParsingXMLTutorialCh15-01.pdf)