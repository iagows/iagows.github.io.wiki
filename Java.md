About
Currently in version 12

Basics
Code
If debug
Module-info
?
1
2
3
module AppNameHere {
    requires java.management;
}
Usage
?
1
public static boolean debugging = java.lang.management.ManagementFactory.getRuntimeMXBean().getInputArguments().toString().indexOf("-agentlib:jdwp") > 0;
Links
Official site

CRUD

Wikipedia