---
layout: quote
---

# Challenge: Social Media Profile Creator
Creates a social media profile card using all the string skills from this lesson.



<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/4edd49c35db8?outputOnly=true&runOption=run&start=result"
    class="w-full h-90 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 1.2
---
    
    
# Instructions

<v-clicks>

1. Ask for display name
2. Ask for bio
3. Create upper name
4. Create username (lowercase, spaces replaced with underscores)
5. Count bio characters
6. Print the profile card with formatting

</v-clicks>


---
layout: quote
zoom: 1.2
---
    

# Starting code
    
```python {lines:true}
# Step 1: Ask for full name

# Step 2: Ask for bio

# Step 3: Create upper name

# Step 4: Create username (lowercase, spaces replaced with underscores)

# Step 5: Count bio characters

# Step 6: Print the profile card with formatting
```

---
layout: quote
zoom: 1.1
---
    
   
# Solution
Let's say the user typed `'Ada Lovelace'` as their name and `'I love Python!'` as their bio

    
````md magic-move {lines:true}
```python {*|1}
display_name = input("Enter your full name: ")
bio = input("Write a short bio: ")

upper_name = display_name.upper()
username = "@" + display_name.lower().replace(" ", "_")
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {1|2}
display_name = "Ada Lovelace"
bio = input("Write a short bio: ")

upper_name = display_name.upper()
username = "@" + display_name.lower().replace(" ", "_")
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {2|4}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = display_name.upper()
username = "@" + display_name.lower().replace(" ", "_")
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {4}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "Ada Lovelace".upper()
username = "@" + display_name.lower().replace(" ", "_")
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {4|5}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@" + display_name.lower().replace(" ", "_")
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {5}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@" + "Ada Lovelace".lower().replace(" ", "_")
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {5}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@" + "ada lovelace".replace(" ", "_")
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {5}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@" + "ada_lovelace"
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {5|6}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {6}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = len("I love Python!")

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {6|8|9}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = 14

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {9|10}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = 14

print()
print("==============================")
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {10|11}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = 14

print()
print("==============================")
print(f"  ADA LOVELACE")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {11|12}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = 14

print()
print("==============================")
print(f"  ADA LOVELACE")
print(f"  @ada_lovelace")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```


```python {12|13}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = 14

print()
print("==============================")
print(f"  ADA LOVELACE")
print(f"  @ada_lovelace")
print("==============================")
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {13|14}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = 14

print()
print("==============================")
print(f"  ADA LOVELACE")
print(f"  @ada_lovelace")
print("==============================")
print(f"  I love Python!")
print(f"  ({bio_length} characters)")
print("=" * 30)
```

```python {14|15}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = 14

print()
print("==============================")
print(f"  ADA LOVELACE")
print(f"  @ada_lovelace")
print("==============================")
print(f"  I love Python!")
print(f"  (14 characters)")
print("=" * 30)
```

```python {15|*}
display_name = "Ada Lovelace"
bio = "I love Python!"

upper_name = "ADA LOVELACE"
username = "@ada_lovelace"
bio_length = 14

print()
print("==============================")
print(f"  ADA LOVELACE")
print(f"  @ada_lovelace")
print("==============================")
print(f"  I love Python!")
print(f"  (14 characters)")
print("==============================")
```

```python
display_name = input("Enter your full name: ")
bio = input("Write a short bio: ")

upper_name = display_name.upper()
username = "@" + display_name.lower().replace(" ", "_")
bio_length = len(bio)

print()
print("=" * 30)
print(f"  {upper_name}")
print(f"  {username}")
print("=" * 30)
print(f"  {bio}")
print(f"  ({bio_length} characters)")
print("=" * 30)
```
````