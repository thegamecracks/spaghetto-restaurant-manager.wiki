Sometimes, there's a chance that during execution of your program, an error occurs and it crashes. In this library's case, that could lead to losing the business's data. To mediate this, the `Manager` class provides a context manager to be used for wrapping any code that affects the business:
```py
import decimal

from spaghettorm import Manager, Business

business = Business()
manager = Manager(business, filepath='business.sav')

with manager.start_transaction():
    business.balance = decimal.Decimal('40000')
    manager.run()
```
This will call `business.save_business()` when exiting the context manager even after an unhandled exception.
Note however that this could lead to corrupt save files if an exception occurs during a non-atomic data modification of the business.