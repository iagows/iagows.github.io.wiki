## About
Currently in version C++17

## Basics
[Fixed width integer types](https://en.cppreference.com/w/cpp/types/integer)

## Examples

### Hello World
``` cpp
//============================================================================
// Name        : Codes.cpp
// Author      : Iago
// Version     :
// Copyright   : 
// Description : Hello World in C++, Ansi-style
//============================================================================
 
#include <iostream>
using namespace std;
 
int main() {
    cout << "Hello World!!!" << endl; // prints Hello World!!!
    return 0;
}
```

## Class

### Header and Body
### Friendship and Inheritance
#### Abstract Class

At least one pure _virtual_ method.

``` cpp
#ifndef SHAPE_H_
#define SHAPE_H_
class Shape
{
  public:
    Shape();
    virtual ~Shape();
    virtual void moveX(int x) = 0;
    virtual void moveY(int y) = 0;
    virtual void update();
};
#endif
```

``` cpp
#include "shape.h"
Shape::Shape(){
 
}
 
Shape::~Shape(){
 
}
 
void Shape::update(){
 
}
```

#### Interface
Just Header and pure _virtual_ methods.

``` cpp
#ifndef SHAPE_H_
#define SHAPE_H_
class Shape
{
  public:
    Shape();
    virtual ~Shape();
    virtual void moveX(int x) = 0;
    virtual void moveY(int y) = 0;
    virtual void update() = 0;
};
#endif
```

#### Using
Sometimes you overload a method/function of the abstract class...

``` cpp
class classA {
    public:
        void func(char[]){};    
};
 
class classB : public classA { 
    public:
        void func(int){};
};
 
int main(){
    int a;
    char b[20];
    classB objB;
    objB.func(a);    //this one is fine
    objB.func(b);    //here's the problem!
    return 0;
}
```
... and you get an error. That's because the child class found an implementation. Let's "call" the other...
``` cpp
class classB : public classA {
    public:
        using classA::func;
        void func(int){};
};
```
## Code

## Links

[Official site](https://isocpp.org/)

[Wikipedia](https://en.wikipedia.org/wiki/C%2B%2B)