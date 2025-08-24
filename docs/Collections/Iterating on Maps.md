This lesson covers the different ways you can loop through the key-value pairs in a Dart Map.

You can't loop over a Map directly like you can with a List or Set. A `for-in` loop requires an **Iterable**, which is a collection of items that can be accessed one after another in a sequence. A Map itself isn't a simple sequence; it's a collection of pairs. However, a Map provides three helpful properties (`.keys`, `.values`, and `.entries`) that give you an Iterable to loop over.

---

### ## Method 1: Iterating Over Keys

If you need to work with the keys of a map, you can loop through the `.keys` property. Inside the loop, you can use the key to look up its corresponding value.

Dart

```
var person = {'name': 'Andrea', 'age': 37, 'height': 1.84};

for (final key in person.keys) {
  print('$key: ${person[key]}');
}
```

**Output:**

```
name: Andrea
age: 37
height: 1.84
```

---

### ## Method 2: Iterating Over Values

If you only care about the values and don't need the keys, you can loop directly over the `.values` property for more concise code.

Dart

```
var person = {'name': 'Andrea', 'age': 37, 'height': 1.84};

for (final value in person.values) {
  print(value);
}
```

**Output:**

```
Andrea
37
1.84
```

---

### ## Method 3: Iterating Over Entries (Recommended)

When you need **both the key and the value** at the same time, the most efficient method is to loop over the `.entries` property. Each `entry` is a `MapEntry` object that has a `.key` and a `.value` property.

This is better than looping over the keys and looking up the value each time because it's more direct and slightly more performant.

Dart

```
var person = {'name': 'Andrea', 'age': 37, 'height': 1.84};

for (final entry in person.entries) {
  print('${entry.key}: ${entry.value}');
}
```

**Output:**

```
name: Andrea
age: 37
height: 1.84
```

---

### ## Going a Step Further: The `forEach` Method

A more modern, functional way to iterate over a map is by using the `.forEach()` method. This is a very common and readable alternative to the `for-in` loop with `.entries`.

The `.forEach()` method takes a function that gives you direct access to the `key` and `value` for each pair.

Dart

```
var person = {'name': 'Andrea', 'age': 37, 'height': 1.84};

person.forEach((key, value) {
  print('$key: $value');
});
```

This produces the exact same output as the `.entries` loop but is preferred by many developers for its concise syntax.

### ## Summary

- To loop over **keys only**, use `.keys`.
    
- To loop over **values only**, use `.values`.
    
- To loop over **both keys and values**, use `.entries` or, even better, the `.forEach()` method.