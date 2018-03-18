## plugins

Definitions of plugins can be founded under [`/src/main/java/org/fmgroup/mediator/plugin`](https://github.com/mediator-team/mediator/tree/master/src/main/java/org/fmgroup/mediator/plugin).

### how plugin systems work

The plugin systems in **Mediator** is implemented based on Java reflections. When the application is started, it scans all the Java class files under a certain path (currently it is set to be `org/fmgroup/mediator/plugins`) and regards all classes that implement the interface `Plugin` as plugins in our system.

Basically, it means that if you want to implement a new plugin for this system, just put a new class wherever under that path and implement the interface `Plugin`. The methods of this interface can be seen in the source code.

There are several different types of plugins (we will introduce later). But only `Command` plugins are directly invoked by the core system.

Note that when we run a program under command-line, usually we type
```
<program> <arg1> <arg2> ...
```
In our case, when you run the **Mediator** [core program](https://github.com/mediator-team/mediator/blob/master/src/main/java/org/fmgroup/mediator/core/Core.java), the `main` function tries to take all arguments from the command-line and check whether `<arg1>` is an identifier of an available command. For example, when we run

```
java -jar mediator.jar generate
```

## commands

Commands available now are listed as follows:

- CommandGenerate: generate Mediator models to executable programs. It relies on other generator plugins to work.
- CommandParse: parse Mediator models and print the results on the screen. This command is mainly used to test whether the parser works properly

## generators