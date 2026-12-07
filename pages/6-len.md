---
layout: quote
zoom: 1.2
---

# The len() Function


<v-click>

The `len()` function counts how many characters are in a string:

</v-click>

<v-click>

````md magic-move {lines:true}
```python
print(len("Angela"))
```

```python
print(6)  
```

```python
print(6)               # Outputs: 6
```

```python
print(len("Angela"))   # Outputs: 6
```

````


</v-click>

---
layout: quote
zoom: 1.2
---


# Using len() with variables

<v-click>

````md magic-move {lines:true}
```python {*|1}
name_length = len("Angela")
print(name_length)
```

```python {1|2}
name_length = 6
print(name_length)
```

```python {2}
name_length = 6
print(6)
```

```python {2}
name_length = 6
print(6)                     # Outputs: 6
```

```python
name_length = len("Angela")
print(name_length)           # Outputs: 6
```
````

</v-click>
