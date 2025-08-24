Of course. This lesson introduces **`collection-if`**, a modern Dart feature designed to make building collections more declarative and readable.

It allows you to conditionally include an element inside a collection literal (like a `List`) when you define it, rather than adding it later.

---

### ## The Traditional Way

As the transcript first shows, if you wanted to conditionally add items to a list, you would have to:

1. Create a mutable list.
    
2. Write separate `if` statements after the list is created.
    
3. Call the `.add()` method inside each `if` block.
    

Dart

```
// The "old" way
const addBlue = false;
const addRed = true;

// 1. Create a mutable list
var colors = ['grey', 'brown'];

// 2. Write separate 'if' statements
if (addBlue) {
  colors.add('blue');
}
if (addRed) {
  colors.add('red');
}

print(colors); // Output: [grey, brown, red]
```

---

### ## The Modern Way: `collection-if`

`Collection-if` lets you embed this same logic directly inside the list when you create it. The syntax is simply `if (condition) element`.

This approach is more readable because the logic for including an item is right there with the item itself. It also allows you to declare the final collection from the start, which is better for writing predictable, immutable code.

Dart

```
// The modern way with collection-if
const addBlue = false;
const addRed = true;

final colors = [
  'grey',
  'brown',
  if (addBlue) 'blue', // This will not be included
  if (addRed) 'red',   // This will be included
];

print(colors); // Output: [grey, brown, red]
```

**Key Points from the transcript**:

- This is a special syntax,
    
    **not** a regular `if` statement. 1
    
- It does **not** use curly braces `{}`.
    
- It can only be used
    
    **inside** a collection literal (`[]` for lists, `{}` for sets and maps). 2
    

---

### ## Going a Step Further

#### **Using `if-else` in a Collection**

You can also use an `else` clause with `collection-if`. This is useful for deciding between two potential values.

Dart

```
const isPrimary = false;
final colorPalette = [
  'white',
  'black',
  if (isPrimary) 'red' else 'pink', // Adds 'pink' to the list
];

print(colorPalette); // Output: [white, black, pink]
```

#### **Using `collection-if` in a Map**

This feature is not limited to lists; it's also incredibly useful for conditionally including key-value pairs in a map.

Dart

```
const isAdmin = true;
final user = {
  'name': 'Andrea',
  'email': 'test@test.com',
  if (isAdmin) 'role': 'admin', // This key-value pair is only added if isAdmin is true
};

print(user); // Output: {name: Andrea, email: test@test.com, role: admin}
```