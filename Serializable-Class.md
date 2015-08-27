In order to save your objects in files, we implemented a serialisation scheme. A class that can be serialised inherits from class `Serializable`.

To serialise an object `x`, you will open a file in a `ofstream` and call its `serialize(...)` method.

```cpp
ofstream os(...); // load your file

X* x = ...;
x->serialize(os);
```

To deserialise an object `x`, you will load a file in a `ifstream` and call its `deserialize(...)` method.
```cpp
ifstream is(...); // open your file

X* x = ...;
x->deserialize(is);
```


# Create a serialisable class
In this section, we will explain to you how to create a serialisable class `B`. We consider the more general case where `B` is derived from class `A`, which is derived from class `Serializable`.

```cpp
class A : public Serializable;
class B : public A;
```

If you inherit from class `Serializable` directly, you can simply replace `A` by `Serializable` in the latter sections.


## Step 1 - Implement `static string toString()`
This method is used to provide a string representation of class `B`, accessible from _class_ `B`.

```cpp
// in 'B.h'
...
class B : public A
{
     ...
     static string toString() { return "B"; }
     ...
};
```


## Step 2 - Overload `string getClassName(...) const`
This method is used to provide a string representation of class `B`, accessible from an _instance_ of class `B`.

```cpp
// in 'B.h'
...
class B : public A
{
     ...
     virtual string getClassName() const { return B::toString(); }
     ...
};
```

## Step 3 - Overload `void serialize(...) const`
See [this page](https://github.com/mcastron/BBRL/wiki/Overload-%60void-serialize(...)-const%60).

## Step 4 - Overload `void deserialize(...)`
See [this page](https://github.com/mcastron/BBRL/wiki/Overload-%60deserialize(...)%60).

## (optional) Step 5 - Call `Serializable::checkIn(...)` method before using class `B`
This step is necessary if you need to call the non-templated version of `createInstance(…)`.

This method links a class name to a constructor. Class `B` must fulfil those conditions:
  * Class `B` must admit a public constructor `B(std::istream)`.
  * Function `static string B::toString()` must exist.

The constructor can easily be written as follows:

```cpp
// in 'B.h'
...
class B : public A
{
     ...
     B(std::istream& is);
     ...
};
```

```cpp
// in 'B.cpp'
...
B::B(std::istream& is) : ... // call parent class constructor
{
     // Handle the case of a compressed file
     try                             { dDeserialize(is); }
     catch (SerializableException e) { deserialize(is);  }
}
...
```

The call to the `Serializable::checkIn(...)` method for class `B` is:

```cpp
Serializable::checkIn<B>(&Serializable::createInstance<B>);
```