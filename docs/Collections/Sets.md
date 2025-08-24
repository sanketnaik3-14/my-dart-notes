Of course. This lesson introduces another fundamental collection type in Dart called a **Set**.

The most important takeaway is that while both Lists and Sets hold collections of items,

**Sets only store unique values**1. Think of a List as a shopping list where you can have "apples" listed multiple times, but a Set is like a list of party guests—each person is only included once.

---

## ## Creating and Using Sets

You create a Set using curly braces `{}`. This is a key difference from Lists, which use square brackets

`[]`2.

Sets share some similar methods with Lists, like

`add()`, `remove()`, and checking properties like `.length` and `.contains()`3333. However, the rules are slightly different.

- **Adding Items**: When you use `.add()`, the item is only added if it's not already in the Set. Adding a duplicate item does nothing4.
    
- **Accessing Items**: Sets are generally considered **unordered**. You cannot use the index
    
    `[]` operator like you do with lists5. While a method called
    
    `.elementAt(index)` exists, you should use it with caution. It's best to think of Sets as "bags" of items where you primarily care _if_ an item exists, not _where_ it is.
    

Dart

```
// Use modern type annotation for best practice.
Set<String> countries = {'Italy', 'UK', 'Russia'};

// Adding a new item works as expected.
countries.add('Iceland');
print(countries); // Output: {Italy, UK, Russia, Iceland}

// Adding a duplicate item has no effect.
countries.add('Italy');
print(countries); // Output remains: {Italy, UK, Russia, Iceland}

// Check for an item's existence.
print(countries.contains('UK')); // Output: true
```

---

## ## The Superpower of Sets: Mathematical Operations

The real power of Sets comes from the special mathematical operations they support:

**union**, **intersection**, and **difference**6. These are operations you can't perform on Lists.

Let's use the example from the transcript:

Dart

```
Set<String> euCountries = {'Italy', 'UK', 'Russia'};
Set<String> asianCountries = {'India', 'China', 'Russia'};
```

1. **Union**: Combines two sets into a new set with all the items from both. Duplicates (like 'Russia') are automatically included only once7.
    
    Dart
    
    ```
    final allCountries = euCountries.union(asianCountries);
    print(allCountries); // Output: {Italy, UK, Russia, India, China}
    ```
    
2. **Intersection**: Creates a new set containing only the items that exist in **both** of the original sets8.
    
    Dart
    
    ```
    final commonCountries = euCountries.intersection(asianCountries);
    print(commonCountries); // Output: {Russia}
    ```
    
3. **Difference**: Creates a new set with items from the first set that are **not** in the second set9.
    
    Dart
    
    ```
    final nonAsianEuCountries = euCountries.difference(asianCountries);
    print(nonAsianEuCountries); // Output: {Italy, UK}
    ```
    

---

## ## List vs. Set: A Quick Summary

Here’s a simple table to help you remember the key differences:

|Feature|List|Set|
|---|---|---|
|**Syntax**|`['a', 'b']`|`{'a', 'b'}`|
|**Duplicates**|✅ Allowed|❌ Not Allowed|
|**Ordering**|Ordered|Unordered|
|**Element Access**|By index `myList[0]`|`.elementAt(0)` (use with caution)|
|**Key Use Case**|A collection of items in a specific order.|Storing unique items and performing mathematical set operations.|

### ### Pro-Tip: Removing Duplicates from a List

The most common real-world use for a Set is to quickly remove duplicates from a List. It's a simple, one-line operation:

Dart

```
List<String> userInterests = ['Music', 'Sports', 'Cooking', 'Music', 'Reading', 'Sports'];

// Convert the List to a Set to remove duplicates, then back to a List.
List<String> uniqueInterests = userInterests.toSet().toList();

print(uniqueInterests); // Output: [Music, Sports, Cooking, Reading]
```