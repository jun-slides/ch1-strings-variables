---
layout: quote
---

# Exercise Emoji Translator 

Replaces words in a sentence with emojis using .replace().


<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/fb9de0cf0213?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
zoom: 1.2
---
    
    
# Instructions

<v-clicks>

1. Ask user for a sentence
2. Replace "happy" with a smiley emoji
3. Replace "sad" with a sad emoji
4. Replace "pizza" with a pizza emoji
5. Print the translated sentence


</v-clicks>


---
layout: quote
zoom: 1.2
---
    

# Starting code
    
```python {lines:true}
# Step 1: Ask user for a sentence

# Step 2: Replace "happy" with a smiley emoji

# Step 3: Replace "sad" with a sad emoji

# Step 4: Replace "pizza" with a pizza emoji

# Step 5: Print the translated sentence
```

---
layout: quote
zoom: 1.2
---
    
   
# Solution

    
```python {lines:true}    
sentence = input("Enter a sentence: ")

translated = sentence.replace("happy", "🙂")
translated = translated.replace("sad", "😢")
translated = translated.replace("pizza", "🍕")

print()
print(f"Original: {sentence}")
print(f"Translated: {translated}")
```


<v-click>

[MODIFY] Add more word-to-emoji translations (sun ☀️, star ⭐, etc.)

</v-click>