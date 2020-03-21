## About

You must know [C++](Cpp) before coming here.

## Qt - PRO file
```
TEMPLATE = app
CONFIG += console
CONFIG -= app_bundle
CONFIG -= qt
 
unix:!macx: LIBS += -L/usr/local/lib -lSDL2
INCLUDEPATH += /usr/local/include
SOURCES += main.cpp
```

## Where to go now?

[Lazy Foo](https://lazyfoo.net/tutorials/SDL/)