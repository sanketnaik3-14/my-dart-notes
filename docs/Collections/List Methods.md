Excellent, let's dive into this lesson on basic list operations.

This transcript covers the most common properties and methods you'll use to inspect, modify, and query lists in Dart. We can group them into three categories.

---

## ## Inspecting a List (Read-Only Operations)

These are properties that give you information about the list without changing its contents.

- **`.length`**: Returns the number of items in the list1.
    
- **`.isEmpty` / `.isNotEmpty`**: These return `true` or `false` depending on whether the list contains any items. They are more readable than checking
    
    `cities.length == 0`2.
    
- **`.first` / `.last`**: Give you direct access to the first and last items in the list3.
    

**Important Safety Tip**: As the video correctly points out, calling `.first` or `.last` on an empty list will **crash your program**4. Always check if a list

`.isNotEmpty` before trying to access the first or last element.

Dart

```
// Setup
List<String> cities = ['London', 'Paris', 'Moscow'];
List<String> emptyList = [];

// Inspection
print(cities.length);      // Output: 3
print(cities.isNotEmpty);  // Output: true
print(emptyList.isEmpty);    // Output: true
print(cities.first);       // Output: London
print(cities.last);        // Output: Moscow

// This would cause a "Bad state: No element" error:
// print(emptyList.first);
```

---

## ## Modifying a List (Write Operations)

These methods change the contents of the list itself.

- **`.add('value')`**: Adds a new item to the very **end** of the list5.
    
- **`.insert(index, 'value')`**: Adds a new item at a specific **index**, shifting all subsequent items down6.
    
- **`.removeAt(index)`**: Removes the item at a specific index7.
    
- **`.clear()`**: Removes **all** items from the list, making it empty8.
    

Dart

```
List<String> cities = ['London', 'Paris', 'Moscow'];

// Add to the end
cities.add('Tokyo');
print(cities); // Output: [London, Paris, Moscow, Tokyo]

// Insert at the second position (index 1)
cities.insert(1, 'Berlin');
print(cities); // Output: [London, Berlin, Paris, Moscow, Tokyo]

// Remove the third item (index 2, which is now 'Paris')
cities.removeAt(2);
print(cities); // Output: [London, Berlin, Moscow, Tokyo]

// Clear the entire list
cities.clear();
print(cities);       // Output: []
print(cities.isEmpty); // Output: true
```

---

## ## Finding Items in a List

These methods help you search for items within the list.

- **`.contains('value')`**: Returns `true` if the list contains the exact item, and `false` otherwise9.
    
- **`.indexOf('value')`**: Searches the list for an item and returns its **index**. If the item is not found, it returns
    
    **-1**10.
    

The `-1` return value is a very common and useful convention. It allows you to check if an item exists and find its position in a single call.

Dart

```
List<String> cities = ['London', 'Paris', 'Moscow'];

// Contains
print(cities.contains('Paris'));  // Output: true
print(cities.contains('Beijing')); // Output: false

// IndexOf
print(cities.indexOf('Moscow'));  // Output: 2
print(cities.indexOf('Beijing')); // Output: -1

// A practical example
var cityToFind = 'Paris';
var index = cities.indexOf(cityToFind);
if (index != -1) {
  print('$cityToFind is at index $index');
} else {
  print('$cityToFind is not in the list');
}
```

### ### Going a Step Further: Method Chaining

While not in the video, a powerful concept in Dart (and many other languages) is **method chaining**. You can often call methods one after another on a collection.

For example, you could check if the list contains "Paris" and then convert the result to a string in one line.

Dart

```
List<String> cities = ['London', 'Paris', 'Moscow'];

// Chaining .contains() with .toString()
String result = cities.contains('Paris').toString();
print(result); // Output: 'true'

```