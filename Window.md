# Context
```c++ 
class Window {
    ...
    public: static Window* context;
    ...
}
```
Context is a static member of Window that points to the Window that the programmers code is currently referring to (please note that this has **nothing** to do with GLFW's [current context](https://www.glfw.org/docs/3.3/context_guide.html#context_current)). This context can be set by the user, but it is automatically set upon window # # construction. It is used in [GameObject construction](todo).