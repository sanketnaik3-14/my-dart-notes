Of course. This lesson introduces **Maps**, which are one of the most useful and common collection types in programming.

---

## ## What is a Map?

A Map is a collection that stores

**key-value pairs**. 1 Think of it like a real-world dictionary: the

**key** is the word you look up, and the **value** is its definition. Another great analogy is a contact list, where the person's name is the key and their phone number is the value.

The most important rule for maps is that

**every key must be unique**. 2

You create a map using curly braces

`{}`, with a colon separating the key and its value. 3

Dart

```
// The video uses `var`, but modern Dart infers the type perfectly.
var person = {
  'name': 'Andrea', // Key: 'name', Value: 'Andrea'
  'age': 36,        // Key: 'age', Value: 36
  'height': 1.84,   // Key: 'height', Value: 1.84
};
```

---

## ## Type Safety in Maps

Just like with Lists and Sets, it's best to be explicit about the types a map can hold. A map has two generic types: `Map<KeyType, ValueType>`.

In the `person` example, the keys are all `String`s, but the values are a mix of `String`, `int`, and `double`. To allow for mixed value types, we use

`dynamic`. 4

Dart

```
Map<String, dynamic> person = {
  'name': 'Andrea',
  'age': 36,
  'height': 1.84,
};
```

If you knew all your values would be the same type, you would be more specific. For example, a map of product prices:

Dart

```
Map<String, double> productPrices = {
  'Milk': 70.50,
  'Bread': 45.00,
  'Butter': 120.75,
};
```

**Best Practice for Empty Maps**: If you create an empty map, you **must** specify its types.

Dart

```
// Correct way to create an empty map
var userScores = <String, int>{};
```

---

## ## Accessing and Modifying Data

You interact with a map's data using the subscript operator `[]` with the **key**.

- **Reading a value**: `person['name']`
    
- **Updating a value**: `person['age'] = 37` 5
    
- **Adding a new pair**: `person['likesPizza'] = true` 6
    

Dart

```
// Reading a value
final name = person['name'];
print('Name is: $name'); // Output: Name is: Andrea

// Updating an existing value
person['age'] = 37;
print('Updated age is: ${person['age']}'); // Output: Updated age is: 37

// Adding a new key-value pair
person['likesPizza'] = true;
print(person); // Output: {name: Andrea, age: 37, height: 1.84, likesPizza: true}
```

---

## ## Answering the Video's Question

The video ends by asking for the type of the name variable in this line:

`var name = person['name'];` 7

Since the `person` map is defined as `Map<String, dynamic>`, Dart knows the value for any key could be anything. Therefore, the inferred type of the

`name` variable is **`dynamic`**. 8

**How to make this safer**: In the real world, if you _know_ that the value associated with the 'name' key should be a `String`, you can tell Dart by performing a **type cast** using the `as` keyword.

Dart

```
// Safely casting the type
String name = person['name'] as String;

// Now you can safely use String methods on it
print(name.toUpperCase()); // Output: ANDREA
```

---

## ## Other Useful Map Properties

Here are a few more essential tools for working with maps:

- **`.keys`**: Get a collection of all the keys.
    
- **`.values`**: Get a collection of all the values.
    
- **`.containsKey('someKey')`**: Check if a map contains a key (returns `true` or `false`). This is great for avoiding errors.
    

Dart

```
print(person.keys); // Output: (name, age, height, likesPizza)
print(person.values); // Output: (Andrea, 37, 1.84, true)

if (person.containsKey('age')) {
  print('Age is present!');
}
```