First of all we are going to use the namespace `Logicsim` like this:

```cpp
#include <BlaBla>

namespace Logicsim
{
  // declaration
}
```

also, we are following the opaque pointer pattern like this:

the header file:

```cpp
class Node
{
public:
  Node();
  ~Node();
  // methods
private:
  class Private;
  Private * const d;
};
```

the source file:

```cpp
class Node::Private
{
public:
  Private() :  // contructor
    isFoo(false),
    isBar(true),
    ptr(0)
  {}

  bool isFoo;
  bool isBar;
  void *ptr;
};

Node::Node() 
  : d(new Private)
{
}
```