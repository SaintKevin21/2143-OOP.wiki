# Friends (C++ Specific)

## Definition
### In C++, friend functions and friend classes are concepts that allow certain functions or classes to access the private and protected members of another class.

## Example
```cpp
class Box {
private:
    int width;

public:
    Box(int w) : width(w) {}

    // Declare friend function
    friend void printWidth(const Box& b);
};

// Definition of friend function
void printWidth(const Box& b) {
    cout << "Width: " << b.width << endl; //  Can access private member
}