# Python List Methods — Revision Notes

A quick-reference guide to the list functions and methods practiced in [List.py](List.py).

---

## Quick Summary Table

| Method / Function      | What it does                                      | Returns              | Modifies list? | Error if not found? |
|------------------------|---------------------------------------------------|----------------------|----------------|---------------------|
| `len(l)`               | Number of elements in the list                    | `int`                | No             | —                   |
| `l.count(x)`           | How many times `x` appears                        | `int` (0 if absent)  | No             | No                  |
| `l.index(x)`           | Index of the **first** occurrence of `x`          | `int`                | No             | **Yes** `ValueError`|
| `l.append(x)`          | Add `x` as **one** element at the end             | `None`               | Yes            | —                   |
| `l.insert(i, x)`       | Put `x` at index `i`, shift the rest right        | `None`               | Yes            | —                   |
| `l.extend(iterable)`   | Add **each item** of the iterable at the end      | `None`               | Yes            | —                   |
| `l.remove(x)`          | Delete the **first** occurrence of `x`            | `None`               | Yes            | **Yes** `ValueError`|
| `l.pop()` / `l.pop(i)` | Delete and **return** the last item / item at `i` | the removed element  | Yes            | **Yes** `IndexError`|

---

## 1. `len()` — Length of the list

`len()` is a **built-in function**, not a list method (so it's `len(l)`, not `l.len()`).

```python
l = [1, 2, 3, 4, 1]
print(len(l))   # 5  -> total number of elements
```

---

## 2. `count(x)` — Count occurrences

Returns how many times `x` appears. Returns `0` if `x` is not present (no error).

```python
l = [1, 2, 3, 4, 1]
print(l.count(1))   # 2  -> 1 appears twice
print(l.count(5))   # 0  -> 5 is not in the list, but no error
```

---

## 3. `index(x)` — Find position

Returns the index of the **first occurrence** of `x`.

```python
l = [1, 2, 3, 4, 1]
print(l.index(1))   # 0  -> first 1 is at index 0 (the second 1 at index 4 is ignored)
# print(l.index(5)) # ValueError: 5 is not in list
```

### Safe way: check with `in` first

```python
value = int(input("Enter the value: "))
if value in l:
    print('{} is available at index: {}'.format(value, l.index(value)))
else:
    print(value, "is not in the list")
```

> **Tip:** Always check `if x in list` before calling `index()` to avoid a crash.

---

## 4. `append(x)` — Add to the end

Adds **one** element at the end of the list.

```python
l = [1, 2, 3, 4, 1]
l.append(10)
l.append(20)
l.append(30)
print(l)   # [1, 2, 3, 4, 1, 10, 20, 30]
```

### Common pattern: building a list in a loop

```python
l2 = []
for i in range(1, 101):
    if i % 10 == 0:
        l2.append(i)
print(l2)   # [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
```

---

## 5. `insert(index, x)` — Add at a specific position

Puts `x` at `index`; every element from that position onward shifts **one place right**.

```python
l2 = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]
l2.insert(5, 101)
print(l2)   # [10, 20, 30, 40, 50, 101, 60, 70, 80, 90, 100]
#                              ^ index 5
```

### Inserting at the end (same as `append`)

```python
l2.insert(len(l2), 110)   # index == length  -> goes at the end
```

> **Edge cases:**
> - If `index` is larger than the length, `x` is simply added at the end (no error).
> - Negative indexes work too: `l.insert(-1, x)` puts `x` **before** the last element.

---

## 6. `extend(iterable)` — Add many items at the end

Takes an iterable (list, string, tuple, ...) and adds **each of its items** separately.

```python
order_1 = ['chicken', 'mutton', 'fish']
order_2 = ['broiler', 'black_bengal', 'rui']
order_1.extend(order_2)
print(order_1)
# ['chicken', 'mutton', 'fish', 'broiler', 'black_bengal', 'rui']
```

---

## 7. `append()` vs `extend()` — Important difference

| | `append(x)` | `extend(x)` |
|---|---|---|
| Adds | `x` as a **single** element | **each item** inside `x` |
| Length increases by | always 1 | `len(x)` |

### With a list

```python
l1 = [10, 20, 30]
l2 = [40, 50]

l1.append(l2)
print(l1)        # [10, 20, 30, [40, 50]]   -> whole list added as ONE element (nested)
print(len(l1))   # 4

l1 = [10, 20, 30]
l1.extend(l2)
print(l1)        # [10, 20, 30, 40, 50]     -> items added one by one
print(len(l1))   # 5
```

### With a string

```python
l1 = [10, 20, 30]
l1.append('abc')
print(l1)        # [10, 20, 30, 'abc']            -> string added as ONE element

l1.extend('abc')
print(l1)        # [10, 20, 30, 'abc', 'a', 'b', 'c']  -> string is split into characters
```

> **Remember:** `extend()` loops over its argument. A string is iterable, so it gets split into characters.

---

## 8. `remove(x)` — Delete by value

Removes the **first occurrence** of `x`. Returns nothing.

```python
l1 = [10, 20, 10, 20, 40]
l1.remove(40)
print(l1)   # [10, 20, 10, 20]

l1.remove(10)
print(l1)   # [20, 10, 20]   -> only the FIRST 10 is removed

# l1.remove(50)  # ValueError: list.remove(x): x not in list
```

---

## 9. `pop()` — Delete by position and return it

### Without argument → removes the **last** element

```python
l = [10, 20, 30]
print(l.pop())   # 30  -> removed AND returned
print(l)         # [10, 20]
```

### With an index → removes the element at that index

```python
l = [10, 20, 40]
print(l.pop(1))  # 20
print(l)         # [10, 40]
```

> **Errors:** `pop()` on an empty list, or `pop(i)` with an out-of-range index → `IndexError`.

---

## `remove()` vs `pop()`

| | `remove(x)` | `pop(i)` |
|---|---|---|
| Removes by | **value** | **index** (default: last) |
| Returns | `None` | the removed element |
| Error | `ValueError` if value missing | `IndexError` if index invalid / list empty |

---

## Key Takeaways

1. `len()` is a function; everything else here is a method (`list.method()`).
2. `index()` and `remove()` only deal with the **first** occurrence.
3. `append`, `insert`, `extend`, `remove` change the list **in place** and return `None` —
   so `l = l.append(5)` is a bug (it sets `l` to `None`).
4. `pop()` is the only one here that both **modifies** the list and **returns** a value.
5. `append` adds one thing; `extend` adds every item of the thing.
