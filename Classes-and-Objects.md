# Classes and Objects

## Definition

- A **class** is a blueprint for creating objects. It defines **attributes** (data) and **methods** (functions).
- An **object** is an instance of a class — it holds actual data and can use the class's methods.

## 🧪 Example: Class and Object in C++

```cpp
class Dog //class {
public:
    string name;
    int age;

    void bark() {
        cout << name << " says woof!" << endl;
    }

int main() {
    Dog myDog; //object
};