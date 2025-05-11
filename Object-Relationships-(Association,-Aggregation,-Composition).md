# Object Relationships: Association, Aggregation, and Composition

## Definition 
- Composition is a strong form of association where the child object cannot exist independently of the parent object.
- Aggregation is a weaker form of association where the child object can exist independently of the parent object.
- Association is a relationship between two otherwise unrelated objects where one object uses or interacts with another object.

### Example:

```cpp
class Engine {
public:
    void start() { /* ... */ }
};

class Car {
private:
    Engine engine;  // Composition

class Engine {
public:
    void start() { /* ... */ }
};

class Car {
public:
    Engine* engine;  // Aggregation via pointer

