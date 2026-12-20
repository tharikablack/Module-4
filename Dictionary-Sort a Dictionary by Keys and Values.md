# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
my_dict = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}

sorted_keys = dict(sorted(my_dict.items()))

sorted_values = dict(sorted(my_dict.items(), key=lambda x: x[1]))

print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sorted_keys)
print("Sorted by Values:", sorted_values)

## Sample Output
Original Dictionary: {'b': 'banana', 'a': 'apple', 'c': 'cherry'}
Sorted by Keys: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
Sorted by Values: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
## Result
## **Ex: Dictionary – Sort a Dictionary by Keys and Values**

### **Aim**

To write a Python program that sorts a dictionary's keys and values in alphabetical order.

### **Program**

```
my_dict = {'b': 'banana', 'a': 'apple', 'c': 'cherry'}sorted_keys = dict(sorted(my_dict.items()))sorted_values = dict(sorted(my_dict.items(), key=lambda x: x[1]))print("Original Dictionary:", my_dict)print("Sorted by Keys:", sorted_keys)print("Sorted by Values:", sorted_values)
```

### **Output**

```
Original Dictionary: {'b': 'banana', 'a': 'apple', 'c': 'cherry'}
Sorted by Keys: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
Sorted by Values: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
```

### **Result**

Thus, the Python program to sort a dictionary by keys and values in alphabetical order was executed successfully, and the expected output was obtained.
