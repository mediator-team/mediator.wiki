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