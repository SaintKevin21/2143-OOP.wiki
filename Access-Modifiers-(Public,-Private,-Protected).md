# Access Modifiers (Public, Private, Protected)

## Definition
### Public: Members declared as public are accessible from anywhere in the program.
### Protected: Members declared as protected are accessible within their own class and by subclasses.
### Private: Members declared as private are only accessible within their own class.

## Example

```cpp
class Base {
public:
    int a;         // Public - accessible from anywhere
protected:
    int b;         // Protected - accessible in this class and derived classes
private:
    int c;         // Private - accessible only within this class
};
