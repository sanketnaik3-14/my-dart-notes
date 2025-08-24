This is a great exercise that pulls together everything you've learned about Lists, Maps, loops, and handling `null` values to solve a practical problem.

The goal is to calculate the total price of an order (a `List`) by looking up the price of each item in a menu (a `Map`). The program must also gracefully handle items in the order that don't exist on the menu.

---

### ## The Solution Explained

The transcript's solution is a clear, step-by-step approach that is easy to follow.

1. **Set Up the Data**: The program starts with a `Map` for the menu prices and a `List` for the customer's order. 1
    
2. **Initialize a Total**: A `total` variable is created to keep a running sum of the prices. It's initialized to
    
    `0.0` because the prices are decimal numbers. 2
    
3. **Loop Through the Order**: A `for-in` loop iterates through each `item` in the `order` list. 3
    
4. **Look Up the Price**: Inside the loop, it attempts to find the price for the current `item` in the `pizzaPrices` map. 4Crucially, if the
    
    `item` key doesn't exist in the map, the `price` variable will be assigned the value `null`. 5
    
5. **Handle Both Possibilities**: An `if-else` statement checks if the `price` is `null`.
    
    - **If `price` is not `null`**: The pizza is on the menu, and its price is added to the `total`. 6
        
    - **If `price` is `null`**: The pizza is not on the menu, and a message is printed to the console. 7
        
6. **Print the Final Total**: After the loop finishes, the final calculated `total` is printed. 8
    

Here is the complete code from the transcript, updated with modern type annotations for better code safety:

Dart

```
void main() {
  final pizzaPrices = <String, double>{
    'margherita': 5.5,
    'pepperoni': 7.5,
    'vegetarian': 6.5,
  };

  final order = ['margherita', 'pepperoni', 'pineapple'];

  var total = 0.0;

  for (var item in order) {
    final price = pizzaPrices[item];
    if (price != null) {
      total += price;
    } else {
      print('$item pizza is not on the menu');
    }
  }

  print('Total: \$$total');
}
```

---

### ## A More Functional Approach with `fold`

For a more concise solution, you can use the `.fold()` method on the list. This method is perfect for when you want to "reduce" a list to a single value (in this case, the total price).

This approach combines the loop and the total calculation into one elegant statement.

Dart

```
void main() {
  final pizzaPrices = <String, double>{
    'margherita': 5.5,
    'pepperoni': 7.5,
    'vegetarian': 6.5,
  };

  final order = ['margherita', 'pepperoni', 'pineapple'];

  // Use fold to calculate the total.
  // The 0.0 is the starting value for the total.
  final total = order.fold<double>(0.0, (runningTotal, item) {
    final price = pizzaPrices[item];
    if (price != null) {
      return runningTotal + price;
    } else {
      print('$item pizza is not on the menu');
      return runningTotal; // Return the total unchanged.
    }
  });

  print('Total: \$$total');
}
```

Both solutions are correct, but the `.fold()` method is a powerful tool for writing more expressive code once you get comfortable with it.