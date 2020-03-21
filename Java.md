## About

Currently in version 12

## Basics

### Code

#### If debug

##### Module-info
``` java
module AppNameHere {
    requires java.management;
}
```
###### Usage
``` java
public static boolean debugging = java.lang.management.ManagementFactory.getRuntimeMXBean().getInputArguments().toString().indexOf("-agentlib:jdwp") > 0;
```

## Links

[Official site](https://www.java.com/)

[CRUD](https://www.devmedia.com.br/criando-um-crud-com-android-studio-e-sqlite/32815)

[Wikipedia](https://en.wikipedia.org/wiki/Java_(programming_language))