Welcome to the Spaghetto Restaurant Manager wiki!

# Introduction

The Spaghetto Restaurant Manager is 1. a submission for a hackathon, and 2. a program for managing your (virtual) business's inventory and finances.

# How to use

1. Clone the repository
2. Run main.py to start the interface.

Or, if you're planning to use this as a package:  
1. Rename the repo directory to something shorter (such as spaghettorm)  
1. Create a script outside the repo like below and run it:
```py
from spaghettorm import Restaurant, RestaurantManager

restaurant = Restaurant()  # This stores the data about the restaurant and does the simulations
manager = RestaurantManager(restaurant)  # This is the user interface

manager.run()
```