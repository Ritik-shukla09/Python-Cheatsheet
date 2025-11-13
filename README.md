Python CheatSheet – 
1. Array (List) in Python

A list in Python is an ordered, mutable collection of elements. It can contain different data types (integers, strings, floats, even other lists).

Example
fruits = ["apple", "banana", "cherry"]
numbers = [10, 20, 30, 40]
mixed = [1, "hello", 3.14, True]

Common List Methods

| Method         | Description                             | Example                     |
| -------------- | --------------------------------------- | --------------------------- |
| `append(x)`    | Add element to end                      | `fruits.append("orange")`   |
| `insert(i, x)` | Insert element at position `i`          | `fruits.insert(1, "grape")` |
| `remove(x)`    | Remove first occurrence of `x`          | `fruits.remove("banana")`   |
| `pop([i])`     | Remove and return element at index `i`  | `fruits.pop()`              |
| `clear()`      | Remove all elements                     | `fruits.clear()`            |
| `index(x)`     | Return index of first occurrence of `x` | `fruits.index("cherry")`    |
| `count(x)`     | Count number of times `x` appears       | `numbers.count(10)`         |
| `sort()`       | Sort list in ascending order            | `numbers.sort()`            |
| `reverse()`    | Reverse the list                        | `fruits.reverse()`          |
| `copy()`       | Shallow copy of list                    | `new_list = fruits.copy()`  |

Basic List Operations

| Operation             | Example                           | Output                                                  |
| --------------------- | --------------------------------- | ------------------------------------------------------- |
| **Indexing**          | `fruits[0]`                       | `'apple'`                                               |
| **Negative Indexing** | `fruits[-1]`                      | `'cherry'`                                              |
| **Slicing**           | `fruits[0:2]`                     | `['apple', 'banana']`                                   |
| **Concatenation**     | `fruits + ["grape"]`              | `['apple', 'banana', 'cherry', 'grape']`                |
| **Repetition**        | `fruits * 2`                      | `['apple','banana','cherry','apple','banana','cherry']` |
| **Length**            | `len(fruits)`                     | `3`                                                     |
| **Membership Test**   | `'apple' in fruits`               | `True`                                                  |
| **Iteration**         | `for item in fruits: print(item)` | Loops through elements                                  |

2. Dictionary in Python

A dictionary is an unordered, mutable collection that stores data in key–value pairs.
Each key is unique and immutable (string, number, or tuple).

Example
person = {
    "name": "Alice",
    "age": 25,
    "city": "London"
}
Dictionary Methods
| Method                | Description               | Example                       |
| --------------------- | ------------------------- | ----------------------------- |
| `get(key[, default])` | Get value of key          | `person.get("age")`           |
| `keys()`              | Return all keys           | `person.keys()`               |
| `values()`            | Return all values         | `person.values()`             |
| `items()`             | Return key-value pairs    | `person.items()`              |
| `update(dict)`        | Merge another dictionary  | `person.update({"age": 26})`  |
| `pop(key[, default])` | Remove and return value   | `person.pop("city")`          |
| `popitem()`           | Remove last inserted pair | `person.popitem()`            |
| `clear()`             | Remove all items          | `person.clear()`              |
| `copy()`              | Shallow copy              | `copy_person = person.copy()` |

Basic Dictionary Operations
| Operation                  | Example                       | Output                 |
| -------------------------- | ----------------------------- | ---------------------- |
| **Access value**           | `person["name"]`              | `'Alice'`              |
| **Add new key-value**      | `person["country"] = "UK"`    | Adds `'country': 'UK'` |
| **Modify value**           | `person["age"] = 30`          | Updates value          |
| **Delete key**             | `del person["city"]`          | Removes `'city'`       |
| **Length**                 | `len(person)`                 | `3`                    |
| **Membership (key check)** | `"name" in person`            | `True`                 |
| **Loop through keys**      | `for k in person:`            | Loops over keys        |
| **Loop key-value**         | `for k, v in person.items():` | Loops over pairs       |
Sorting a Dictionary
data = {"b": 3, "a": 1, "c": 2}

# Sort by keys
sorted_by_key = dict(sorted(data.items()))
print(sorted_by_key)  # {'a': 1, 'b': 3, 'c': 2}

# Sort by values
sorted_by_value = dict(sorted(data.items(), key=lambda x: x[1]))
print(sorted_by_value)  # {'a': 1, 'c': 2, 'b': 3}

# Sort in descending order by value
desc = dict(sorted(data.items(), key=lambda x: x[1], reverse=True))
print(desc)  # {'b': 3, 'c': 2, 'a': 1}

3. String in Python

A string is a sequence of Unicode characters enclosed in quotes (' ' or " ").
Strings are immutable and ordered.

Example s = "Hello World"
String Methods
| Method               | Description                    | Example                                   |
| -------------------- | ------------------------------ | ----------------------------------------- |
| `upper()`            | Convert to uppercase           | `"hi".upper()` → `'HI'`                   |
| `lower()`            | Convert to lowercase           | `"HI".lower()` → `'hi'`                   |
| `title()`            | Capitalize each word           | `"hello world".title()` → `'Hello World'` |
| `capitalize()`       | Capitalize first letter        | `"python".capitalize()` → `'Python'`      |
| `swapcase()`         | Swap case                      | `"PyThOn".swapcase()` → `'pYtHoN'`        |
| `strip()`            | Remove leading/trailing spaces | `" hello ".strip()` → `'hello'`           |
| `replace(old, new)`  | Replace substring              | `"hello".replace("h", "y")` → `'yello'`   |
| `split([sep])`       | Split into list                | `"a,b,c".split(",")` → `['a', 'b', 'c']`  |
| `join(iterable)`     | Join list into string          | `" ".join(['hi','there'])` → `'hi there'` |
| `find(sub)`          | Find index of substring        | `"hello".find("l")` → `2`                 |
| `count(sub)`         | Count occurrences              | `"banana".count("a")` → `3`               |
| `startswith(prefix)` | Check start                    | `"hello".startswith("he")` → `True`       |
| `endswith(suffix)`   | Check end                      | `"world".endswith("ld")` → `True`         |
| `isdigit()`          | All digits?                    | `"123".isdigit()` → `True`                |
| `isalpha()`          | All letters?                   | `"abc".isalpha()` → `True`                |
| `isalnum()`          | Letters or digits?             | `"abc123".isalnum()` → `True`             |
| `isspace()`          | Only whitespace?               | `"   ".isspace()` → `True`                |

Basic String Operations
| Operation             | Example                  | Output                |
| --------------------- | ------------------------ | --------------------- |
| **Indexing**          | `s[0]`                   | `'H'`                 |
| **Negative Indexing** | `s[-1]`                  | `'d'`                 |
| **Slicing**           | `s[0:5]`                 | `'Hello'`             |
| **Concatenation**     | `"Hello " + "Python"`    | `'Hello Python'`      |
| **Repetition**        | `"Hi!" * 3`              | `'Hi!Hi!Hi!'`         |
| **Length**            | `len(s)`                 | `11`                  |
| **Membership Test**   | `'H' in s`               | `True`                |
| **Iteration**         | `for ch in s: print(ch)` | Prints each character |

References

List Methods: https://www.w3schools.com/python/python_ref_list.asp
Dictionary Methods: https://www.geeksforgeeks.org/python/python-dictionary-methods/
String Methods: https://www.w3schools.com/python/python_ref_string.asp


