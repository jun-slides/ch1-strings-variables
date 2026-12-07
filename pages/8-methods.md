---
layout: quote
zoom: 1.2
---

# String Methods

Strings have built-in tricks called **methods**. Here are the most useful ones:

### Uppercase, Lowercase and Titlecase


````md magic-move {lines:true}
```python 
name = "MUHammad jUNAid"

name.upper()  # MUHAMMAD JUNAID
name.lower()  # muhammad junaid
name.title()  # Muhammad Junaid
```

```python {*|1,3}
name = "MUHammad jUNAid"

name.upper()  
name.lower()  
name.title()  
```

```python {1,3}
name = "MUHammad jUNAid"

"MUHammad jUNAid".upper()  
name.lower()  
name.title()  
```

```python {1,3|1,4}
name = "MUHammad jUNAid"

"MUHAMMAD JUNAID" 
name.lower()  
name.title()  
```

```python {1,4}
name = "MUHammad jUNAid"

"MUHAMMAD JUNAID" 
"MUHammad jUNAid".lower()  
name.title()  
```


```python {1,4|1,5}
name = "MUHammad jUNAid"

"MUHAMMAD JUNAID"
"muhammad junid"
name.title()  
```

```python {1,5}
name = "MUHammad jUNAid"

"MUHAMMAD JUNAID"
"muhammad junid"
"MUHammad jUNAid".title()  
```

```python {1,5|*}
name = "MUHammad jUNAid"

"MUHAMMAD JUNAID"
"muhammad junid"
"Muhammad Junaid"
```

```python 
name = "MUHammad jUNAid"

name.upper()  # MUHAMMAD JUNAID
name.lower()  # muhammad junaid
name.title()  # Muhammad Junaid
```
````

---
layout: quote
zoom: 1.3
---

# Replace Text

````md magic-move {lines:true}

```python {*|1|2}
message = "I like cats"
message.replace("cat", "dog")
```


```python {2}
message = "I like cats"
"I like cats".replace("cat", "dog")
```


```python {2}
message = "I like cats"
"I like dogs"
```

```python 
message = "I like cats"
message.replace("cat", "dog")
```

````