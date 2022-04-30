# Welcome to the eco-perf wiki!

### Twidget sructure

Simplified class diagram for the relationship between twidgets, stacks and interfaces in `cute_terminal`:
``` mermaid
classDiagram
class Stack{
      twidget_t twidget
      data
      config
       ...
    }

class Twidget {
    vector2i pos
    vector2i size
    bool is_floating
    ...
    void *stack_ptr
    void *interface_ptr
}

class Interface{
    void update(twidget_t*)
    void draw(twidget_t*)
    void free(twidget_t*)
}

Twidget *-- Stack: Contains
Stack <.. Twidget: Points to
Twidget ..> Interface: Points to

```