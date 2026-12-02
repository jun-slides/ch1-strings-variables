---
layout: quote
---

# Challenge: Social Media Profile Creator
Creates a social media profile card using all the string skills from this lesson.



<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/4edd49c35db8?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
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
---
    
   
# Solution

    
```python {lines:true}    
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

