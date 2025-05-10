# Encapsulation

## Definition
Encapsulation is the OOP principle of **bundling data (variables)** and **methods that operate on that data** into a single unit, typically a class, and **restricting access** to some of the object's components.

## Key Features
- Achieved using **access modifiers**: `public`, `private`, and `protected`.
- Helps protect object integrity by **preventing unauthorized access**.
- Supports **data hiding**, a related concept.

## Example 
#include <iostream>
using namespace std;

class BankAccount {
private:
    double balance;  // Private member variable (data hiding)

public:
    // Constructor
    BankAccount(double initialBalance) {
        if (initialBalance >= 0)
            balance = initialBalance;
        else
            balance = 0.0;
    }

    // Public method to deposit money
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }

    // Public method to get the current balance
    double getBalance() const {
        return balance;
    }
};

int main() {
    BankAccount myAccount(100.0);  // Create an account with $100

    myAccount.deposit(50.0);       // Deposit $50
    cout << "Current Balance: $" << myAccount.getBalance() << endl;

    return 0;
}
