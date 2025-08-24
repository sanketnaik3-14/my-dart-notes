This is a fantastic and very important lesson that clarifies a common point of confusion in Dart: how `var`, `final`, and `const` behave with collections like lists.

The key takeaway is understanding the difference between the **variable** (the "label") and the **list itself** (the "box of items").

---

### ## `final`: The Label is Permanent, but the Box is Not

When you declare a list with `final`, you are making the **variable itself** constant. Think of it as a permanent label stuck to one specific box.

- You
    
    **cannot** re-assign the variable to a different box (a new list)1.
    
- However, you
    
    **can** still change the items _inside_ that original box because the box itself is still mutable (changeable)2.
    

Dart

```
// The 'cities' label is permanently assigned to this specific list.
final cities = ['London', 'Paris', 'Moscow'];

// ❌ ERROR: You can't make 'cities' point to a new list.
// cities = ['Venice', 'Rome']; // This is forbidden.

// ✅ ALLOWED: You can change the contents of the original list.
cities[1] = 'Venice'; // 'Paris' is replaced with 'Venice'.
cities.add('Tokyo');  // 'Tokyo' is added to the end.

print(cities); // Output: [London, Venice, Moscow, Tokyo]
```

### ## `const`: Both the Label and the Box are Locked

When you use `const`, you are creating a **compile-time constant**. This is much stricter than `final`. It makes both the variable (the label) and the list itself (the box and all its contents) completely **immutable** (unchangeable).

- You
    
    **cannot** re-assign the variable to a new list3.
    
- You also
    
    **cannot** change the contents of the list in any way4.
    

Dart

```
// This list is a compile-time constant. It's frozen.
const cities = ['London', 'Paris', 'Moscow'];

// ❌ ERROR: You can't make 'cities' point to a new list.
// cities = ['Venice', 'Rome'];

// ❌ ERROR: You can't change the contents of the list.
// cities[1] = 'Venice';
// cities.add('Tokyo');
```

**Up-to-Date Note**: The video mentions that modifying a `const` list gives you a _runtime_ error (an error when you run the code)5. While this was true in the past, modern Dart analyzers are much smarter! Today, attempting to modify a

`const` list will give you an immediate **compile-time error** in your code editor, which is much better because it prevents you from even running faulty code.

---

### ## Summary Table

Here's a simple way to remember the rules:

| Keyword | Can you re-assign the variable? | Can you modify the list's contents? |
| ------- | ------------------------------- | ----------------------------------- |
| `var`   | ✅ Yes                           | ✅ Yes                               |
| `final` | ❌ No                            | ✅ Yes                               |
| `const` | ❌ No                            | ❌ No                                |