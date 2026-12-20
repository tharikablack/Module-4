# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
my_list = [10, 20, 30, 40]

try:
    print("Element:", my_list[5])

except IndexError:
    print("Error: Index is out of range")

## Output
Error: Index is out of range
## Result
## **Ex: Exception Handling in Python – Avoiding Index Errors**

### **Aim**

To write a Python program that handles an `IndexError` when trying to access an element beyond the available range of a list.

### **Program**

```
my_list = [10, 20, 30, 40]try:    print("Element:", my_list[5])except IndexError:    print("Error: Index is out of range")
```

### **Output**

```
Error: Index is out of range
```

### **Result**

Thus, the Python program to handle an `IndexError` using exception handling was executed successfully, and the expected output was obtained.
