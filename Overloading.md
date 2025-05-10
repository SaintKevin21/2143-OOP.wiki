# Overloading in OOP

## Definition
**Method Overloading** allows multiple methods or operators to share the same name but differ in:
- **Number of parameters**
- **Types of parameters**

### Example 
```cpp
class Printer {
public:
    void print(int i);
    void print(double d);
    void print(string s);
};

# Operator Overloading


## Example
**Operator Overloading** allows developers to redefine how standard C++ operators behave when used with **user-defined types** .


    // Overload the + operator
    Complex operator+(const Complex& other) const {
        return Complex(real + other.real, imag + other.imag);
    }
