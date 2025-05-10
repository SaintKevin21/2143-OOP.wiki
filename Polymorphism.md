# Polymorphism

## Definition
Polymorphism means "many forms." In OOP, it allows objects of **different classes** to be **treated as objects of a common base class**.

## Types of Polymorphism
- **Compile-time (Static)**
- **Runtime (Dynamic)**

## Example in C++

cpp
class Animal {
public:
    virtual void speak() {
        cout << "The animal makes a sound." << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override {
        cout << "The dog barks." << endl;
    }
};

int main() {
    Animal* a1 = new Dog();
 
    a1->speak();  // The dog barks.

    delete a1;
}