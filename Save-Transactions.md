Sometimes, there's a chance that during execution of your program, an error occurs and it crashes. In this library's case, that could lead to losing the business's data. As such, the `Manager` class provides a context manager to wrap any code that affects the underlying Business and saves it to a filepath when it exits:
```py
import decimal

from spaghettorm import Manager, Business

business = Business()
manager = Manager(business, filepath='business.sav')

with manager.start_transaction():
    business.balance = decimal.Decimal('40000')
    manager.run()
```