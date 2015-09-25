# Welcome to the JavaTrieLibrary wiki!

This is the requirement doc.

**What is being built?**
- A Trie based Java library.

**What is the immediate application?**
- Like in a keyboard, when a user types a part of a word, I want to guess the most probable (popular) next alphabet that he or she may type. I also want a list of most probable words.

**What are the features?**
- Every node will have a general frequency index, calculated from the general frequency (from popular literature) of the words that the subtree contain. This will be called popularity index.
- Every node will have a count of how many words contain in that subtree (count of leaf nodes).
- Every node should be able to tell the most popular words in that subtree.
- User should be able to add new words at the runtime, and assign popularity. In other words, the library should learn.

**Any additional features?**
- User should be able to dump all the words with frequency data.
- User should be able to pretty print a subtree.

**What are the application(s)?**

1. Android keypad word guessing.
2. 