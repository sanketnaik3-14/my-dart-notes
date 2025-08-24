Yes, this is the same transcript on **Lists** that you sent before. Let's go through it step-by-step.

This lesson introduces you to one of the most fundamental concepts in programming: a **List**. A list is simply a collection of items, which in other languages might be called an "array"1.

---

### ## Creating and Accessing Lists

The lesson first shows how to create a list and access its elements2. A key takeaway is that lists are

**zero-indexed**, meaning the first item is at index 0, the second at index 1, and so on3.

A modern and safer way to write the lesson's code is by explicitly declaring the list's type. Since the list holds strings of text, we'll declare it as a `List<String>`.

Dart

```
// The video uses `var cities`. Declaring the type is better practice.
List<String> cities = ['London', 'Paris', 'Moscow'];

// Access the first element at index 0.
print(cities[0]); // Output: London

// Access the third element at index 2.
print(cities[2]); // Output: Moscow

// Trying to access an index that doesn't exist will cause an error.
// print(cities[3]); // This would crash the program.
```

---

### ## Modifying a List

You can also change an item in a list by accessing its index4.

Dart

```
List<String> cities = ['London', 'Paris', 'Moscow'];

// Change the value at index 1.
cities[1] = 'Rome';

print(cities); // Output: [London, Rome, Moscow]
```

---

### ## Looping Through a List

The transcript covers two ways to go through every item in a list: the

`for-in` loop and the classic `for` loop5.

1. **The `for-in` loop (Recommended)**: This is the cleaner and more common way to loop when you just need each item's value6.
    
    Dart
    
    ```
    List<String> cities = ['London', 'Rome', 'Moscow'];
    
    for (var city in cities) {
      print(city);
    }
    // Prints each city on a new line.
    ```
    
2. **The classic `for` loop**: This is useful if you need the **index** of each item while you're looping7.
    
    Dart
    
    ```
    List<String> cities = ['London', 'Rome', 'Moscow'];
    
    for (int i = 0; i < cities.length; i++) {
      print('Item at index $i is ${cities[i]}');
    }
    ```
    

---

### ## Going Beyond the Basics

To bring you up to date, here are some powerful features of Dart lists that are essential for modern Flutter development.

#### **Useful Properties and Methods**

Lists come with many handy built-in functions.

Dart

```
List<String> cities = ['London', 'Rome', 'Moscow'];

// Get the first and last items.
print(cities.first); // Output: London
print(cities.last);  // Output: Moscow

// Add a new item to the end.
cities.add('Tokyo');
print(cities); // Output: [London, Rome, Moscow, Tokyo]

// Check if the list contains a specific item.
print(cities.contains('Paris')); // Output: false
```

#### **Immutable Lists**

In Flutter, you'll often want to create lists that cannot be changed. This helps prevent bugs. You can do this with the `const` keyword.

Dart

```
const constantCities = ['London', 'Paris', 'Moscow'];

// Any attempt to change this list will result in an error.
// constantCities.add('Tokyo'); // ERROR
```