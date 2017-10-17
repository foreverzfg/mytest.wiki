法1：
Utility that detects various properties specific to the current runtime environment, such as Java version and the availability of the sun.misc.Unsafe object.
You can disable the use of sun.misc.Unsafe if you specify the system property io.netty.noUnsafe.

法2：在file菜单settigns->java Compiler中   Project bytecode version中选择对应的Jdk版本； Use compiler中选择javac
    在在file菜单settigns->Debugger中不勾选 Force Classjc VM for JDK 1.3X and eariler