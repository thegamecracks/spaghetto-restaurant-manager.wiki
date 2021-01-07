This page outlines the purpose of all the classes provided (not related to UI).

# Classes

### Business
Stores all inventory and financial data about the business and provides methods to save and load the business from disk. It also tracks the time using a simplified 48-week year system. It also provides a metadata attribute for storing info such as the popularity of the business and the loans the UI can select from.

### Dish
A dataclass consisting of a name, items required to make the dish, its price, and simulation data which are the last month's sales and total value of each item consumed from the inventory. The simulation data is updated by `Restaurant.sell_dish()`.

### DishMenu
A subclass of `Inventory` which maps names to their dishes. Used by `Restaurant`.

### Inventory
This contains all the items that a `Business` has, mapping names to `InventoryItem`. Supports the iterator protocol (iterates through InventoryItems, not their keys), and some set/dict-like methods.

### InventoryBase
An abstract base class providing most of the special methods and default implementations for `Inventory` and `InventoryItem`.

### InventoryItem
A subclass of `InventoryBase` mapping decimals to `InventoryItemEntry`. This object is specialized for `Inventory`. It provides an interface similar to `Item` but tracks added items with different unit prices separately. This allows the total value of the item to be accurately calculated after subtracting from it, and can provide the exact cost of some quantity of the item using the `cost_of()` method.

### InventoryItemEntry
A dataclass containing a quantity and its unit price. Used by `InventoryItem`.

### Item
A dataclass designed for general purpose use such as user input, being purchased by a `Business`, adding to an `Inventory`, or storing ingredient data for a `Dish`.

### Loan
A dataclass for a loan or subsidy. Businesses can store these in a `LoanMenu` and directly modify them as time progresses. It provides a `check(Business)` method to test if a business qualifies for the loan.

### LoanInterestType
An integer enumeration specifying what kind of interest a loan uses. It can either be simple or compound. Compound is broken up into annual, monthly, biweekly, and weekly. Their values correspond to the number of times the interest compounds in a year.

### LoanMenu
A subclass of `Inventory` designed for loans. This provides `from_random(length: int)` which randomly generates loans and subsidies. This is stored in the business's metadata and used by the UI to provide options to select from. For subsidies, the UI should remove them from the menu after they have been applied.

### LoanPaybackType
An integer enumeration specifying how frequently the business should automatically send payments for a loan, either weekly, biweekly, monthly, or annually. Their values corresponds to the number of weeks between each payment.

### LoanRequirement
A requirement that a business needs to meet to qualify for a loan/subsidy. It statically stores the loan's type of requirement, the optional lower and upper bounds for that requirement, and an optional description. If there is no description, it is automatically generated based on the other fields. It provides a `check(Business)` method that is used by `Loan` to check if a business qualifies for the particular requirement.

### LoanRequirementType
An integer enumeration indicating the type of requirement a `LoanRequirement` is. It can check for monthly revenue, monthly expenses, or number of employees. Their values have no meaning but are required to be consistent for saves.

### Manager
This provides methods and settings on top of a `Business` related to describing objects in text form, looking up items, save management, and a `run()` method to start the user interface.

### Restaurant
A subclass of `Business` adding a menu of dishes and methods to interact with those dishes and generate their sales figures.

### RestaurantManager
A subclass of `Manager` with its own methods for handling dishes.

### Transaction
A dataclass storing info about a business's transaction. It has a title, the change in balance, the week it was done on, and the type of transaction.

### TransactionType
An integer enumeration specifying the type of a transaction. It can mark the transaction as a purchase (inventory), sales revenue, loan income/payment, or income from subsidy. Their values have no meaning but are required to be consistent for saves.

# Entity Relationship Diagram
![Diagram of the relationships between classes](https://raw.githubusercontent.com/thegamecracks/spaghetto-restaurant-manager/main/images/wiki/SpaghettoER.svg)