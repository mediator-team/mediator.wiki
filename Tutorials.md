## 0 download and build the project

when you run the main function in Core.java or run the packaged jar file under terminal, it will print something like this:

```
Mediator Backend ver. 0.0.1
Loading plugins ... loaded.
==================== Plugins list ====================

> Simulator ver. 0.0.1 (a simple simulator based on parallel semantics)
> Arduino C code generator ver. 0.0.1 (providing support for Arduino C code generation)

================= Supported Commands =================

-  selfcheck (from plugin <built-in>)
-       help (from plugin <built-in>)
-      debug (from plugin <built-in>)
-   generate (from plugin <built-in>)
-      parse (from plugin <built-in>)

please use `<mediator> <command> -h` for further details about commands.
```

The default output of mediator lists the plugins in the system, and more specifically the commands that can be executed. You can always use the `-h` option to show detailed help on a certain command.

## 1 a simple mediator model

We write a simple automaton without input and output, like this
```
automaton counter () {
  variables {
    p : int 0 .. 1023 init 0;
  }
  transitions {
    true -> {
      p = (p + 1) % 1024;
    }
  }
}
```

You can save the model as `counter.med` and use the `parse` command to test whether the model is correct under the current syntax definition.

```
./mediator.jar parse counter.med
```

and it will display

```
automaton counter () {
	variables {
	 	p: int 0 .. 1023 init 0;
	}
	transitions {
		true -> p = p + 1 % 1024;
	}
}
```

## 2 generate the model to an executable piece of code

```
generate resources/models/test/counter.med -e counter -t arduino
```