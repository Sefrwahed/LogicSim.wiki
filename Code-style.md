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

**Note** don't use the opaque pointer pattern with small data-structure classes, but If you find yourself dealing with a big amount of data and you have to declare a lot of methods, then you should follow the opaque pointer pattern

See those examples:

**classes in the following link don't implement opaque pointer:**

https://projects.kde.org/projects/extragear/graphics/digikam/repository/revisions/master/entry/libs/database/dbjobs/dbjobinfo.h

**the following class implementation uses opaque pointer:**

`header file:`
https://projects.kde.org/projects/extragear/graphics/digikam/repository/revisions/master/entry/libs/dtrash/dtrashitemmodel.h

`source file:`
https://projects.kde.org/projects/extragear/graphics/digikam/repository/revisions/master/entry/libs/dtrash/dtrashitemmodel.cpp