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
This method is used to serialise an instance of class `B`.

```cpp
// in 'B.h'
...
class B : public A
{
     ...
     virtual void serialize(std::ostream& os) const;
     ...
};
```

```cpp
// in 'B.cpp'
...
void B::serialize(ostream& os) const
{
     A::serialize(os);
	
	
     os << B::toString() << "\n";
     os << n << "\n";
	
     /* insert your variables in 'os' here */
}
...
```

where `n` is the number of parameters to store.

We present to you different schemes to help you to store your data in `os`.

### Storing a `bool`

```cpp
bool b = ...;
os << (b ? 1 : 0) << "\n";
```

### Storing an `int`

```cpp
int a = ...;
os << a << "\n";
```

### Storing a `double`

```cpp
double f = ...;
os << f << "\n";
```

### Storing a `string`

```cpp
string str = ...;
os << str << "\n";
```

### Storing a `vector<T>`

```cpp
vector<T> v = ...;
os << v.size() << "\n";
for (unsigned int i = 0; i < v.size(); ++i) { /* store v[i] in 'os' */ }
```

### Storing a `X*`
Class `X` must inherit from class `Serializable` or a class derived from it.

```cpp
X* x = ...;

if (!x) { os << 0 << "\n"; }
else
{
     os << 1 << "\n";

     stringstream sstr;
     x->serialize(sstr);

     os << sstr.str().length() << "\n";
     copy(istreambuf_iterator<char>(sstr),
          istreambuf_iterator<char>(),
          ostreambuf_iterator<char>(os));
}
```

## Step 4 - Overload `void deserialize(...)`
This method is used to deserialise an instance of class `B` from a file.

```cpp
// in 'B.h'
...
class B : public A
{
     ...
     virtual void deserialize(std::istream& is)
                         throw (SerializableException);
     ...
};
```

```cpp
// in 'B.cpp'
...
void B::deserialize(istream& is) throw (SerializableException)
{
     B::deserialize(is);
     
     string tmp; // used to call 'getline(...)'
	
	
     // Class name check
     if (!getline(is, tmp)) { throwEOFMsg("class name"); }
     string className = tmp;
     if (className != B::toString())
     {
          string msg = "Error with 'class name'.\n";
          throw SerializableException(msg);
     }
	
	
     // Number of parameters
     if (!getline(is, tmp)) { throwEOFMsg("number of parameters"); }
     int n = atoi(tmp.c_str());

     int i = 0; // used to retain the number of parameters read
     
     
     /* retrieve your variables from 'is' here */
     
     
     // Number of parameters check
     if (n != i)
     {
          string msg = "Error with 'number of parameters'.\n";
          throw SerializableException(msg);
     }


     // Check integrity (if 'checkIntegrity()' is implemented)
     #ifndef NDEBUG
     checkIntegrity();
     #endif
}
...
```
At this point, we ensured that the file represented by `is` is a file representing an object of class `B`. We also retrieved `n`, which is the number of parameters to be read. Variable `i` is used to retain the number of variables that has been read.

This function throws a `SerializableException` whenever an error occurred. Besides, we implemented the method `static void throwEOFMsg(...)` in `Serializable` class. This method throws an exception and notifies the user that an error has occurred when reading the specified variable.

We present to you different schemes to help you retrieve your data in `os`.
### Retrieving a `bool`

```cpp
if (!getline(is, tmp)) { throwEOFMsg("b"); }
bool b = (atoi(tmp.c_str()) != 0);
++i;
```

### Retrieving an `int`

```cpp
if (!getline(is, tmp)) { throwEOFMsg("a"); }
int a = atoi(tmp.c_str());
++i;
```

### Retrieving a `double`

```cpp
if (!getline(is, tmp)) { throwEOFMsg("f"); }
double f = atof(tmp.c_str());
++i;
```

### Retrieving a `string`

```cpp
string str;
if (!getline(is, str)) { throwEOFMsg("str"); }
++i;
```

### Retrieving a `vector<T>`

```cpp
if (!getline(is, tmp)) { throwEOFMsg("v"); }
int vSize = atoi(tmp.c_str());

vector<T> v;
for (unsigned int i = 0; i < vSize; ++i)
{
     if (!getline(is, tmp)) { throwEOFMsg("v"); }
     T vi = ... // retrieve 'v[i]'
     v.push_back(vi);
}
++i;
```

### Retrieving a 'X*'
Class `X` must inherit from class `Serializable` or a class derived from it.

```cpp
if (!getline(is, tmp)) { throwEOFMsg("x"); }
int hasX = (atoi(tmp.c_str()) != 0);

X* x;
if (!hasX) { x = 0; }
else
{
     if (!getline(is, tmp)) { throwEOFMsg("x"); }
     unsigned int sstrLength = atoi(tmp.c_str());

     stringstream sstr;
     tmp.resize(sstrLength);
     is.read(&tmp[0], sstrLength);
     sstr << tmp;

     x = dynamic_cast<X*>(Serializable::createInstance<X>(sstr));
}
++i;
```

This code is correct if, and only if, class `X` is a concrete class.

If class `X` is abstract, you need to add a few modifications. For example, imagine that class `Y` is a concrete class derived from `X`. The file `is` stores an object of class `Y`, but class `B` stores a pointer to an object of class `X`.

```cpp
// in 'Y.h'
...
class Y : public X { ... };
```

```cpp
// in 'B.h'
...
class B : public A
{
     ...
     X* x; // stores an instance of class 'Y'
};
```

First, you will need to retain the base class of Variable `x` to be class `Y`. To this end, when serialising an instance of `B`, you will need to store a string representing the base class of `X`.

```cpp
string xClassStr = x->getClassName();
```
Finally, when retrieving `x` from file `is`, you will call a non-templated version of `createInstance(...)`.

```cpp
if (!getline(is, tmp)) { throwEOFMsg("x"); }
int hasX = (atoi(tmp.c_str()) != 0);

X* x;
if (!hasX) { x = 0; }
else
{
     if (!getline(is, tmp)) { throwEOFMsg("x"); }
     unsigned int sstrLength = atoi(tmp.c_str());

     stringstream sstr;
     tmp.resize(sstrLength);
     is.read(&tmp[0], sstrLength);
     sstr << tmp;

     //x = dynamic_cast<X*>(Serializable::createInstance<X>(sstr));       // class 'X' is concrete
     x = dynamic_cast<X*>(Serializable::createInstance(xClassStr, sstr)); // class 'X' is abstract
}
++i;
```

In order to be able to call the non-templated version of `createInstance(...)`, `Serializable::checkIn(...)` must have been called previously for class `X` (see this [[developer_guide:serializable_class#(optional) Step 5 - Call `Serializable::checkIn(...)` method before using class `B`|section]] for more details).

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