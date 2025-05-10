# Inheritance

## Definition
Inheritance is an object-oriented programming principle where a **class (child/derived)** inherits properties and behavior (methods and variables) from another **class (parent/base)**.

## Example

class Animal {
public:
    void speak() {
        cout << "The animal makes a sound." << endl;
    }
};

class Dog : public Animal {
public:
    void bark() {
        cout << "The dog barks." << endl;
    }
};