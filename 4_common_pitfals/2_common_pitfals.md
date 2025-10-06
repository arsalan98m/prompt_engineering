## ⚠️ Common Pitfalls (Galtiyaan) — aur unse bachne ke tareeqay

Yeh wo **common mistakes (galtiyaan)** hoti hain jo log prompt likhte waqt karte hain,
aur phir model se **galat, adhoora, ya confuse answers** milte hain.

---

### 🟥 1. Ambiguous Instructions (Dhundi hui baat karna)

**Problem:**

- Jab aapka prompt **clear nahi hota**
- Jaise: “Yeh improve kar do” (lekin nahi bataya kis cheez ko, kaise improve karna hai)

**Result:**

- Model andaza lagata hai, aur **har baar alag-alag output** deta hai

**Solution:**

- Hamesha **specific** likho: kya chahiye, kis format mein, kitni detail mein

📝 Example
❌ "Mujhe aik review likh do"
✅ "Mujhe ek 3-sentence horror tone mein review likh do jisme ek strength aur ek weakness mention ho."

---

### 🟥 2. Contradictory Instructions (Ulti baatein ek saath keh dena)

**Problem:**

- Jab aap **ek hi prompt mein do opposite cheezein keh dete hain**
- Jaise: “Review short bhi ho aur detailed bhi ho”

**Result:**

- Model confuse ho jaata hai aur output weird hota hai

**Solution:**

- Prompt ko **dobara check karo** ke kahin **conflicting baatein** to nahi likh di

---

### 🟥 3. Too Many Constraints (Bohat zyada rules laga dena)

**Problem:**

- Jab aap prompt mein **bohot saari restrictions** de dete hain
- Jaise: “Formal bhi ho, funny bhi ho, casual bhi ho, aur har line mein rhyme bhi ho”

**Result:**

- Model ka creative thinking block ho jaata hai, output unnatural lagta hai

**Solution:**

- Sirf **positive aur zaroori instructions** do — har cheez pe “don’t” na likho

---

### 🟥 4. Ignoring Token Limits (Length ka dhyan na rakhna)

**Problem:**

- Prompt ya response **bohot lamba** ho jaata hai
- Model ka jawab **beech mein cut** ho jaata hai

**Solution:**

- Prompt mein specify karo: “100 words”, “3 sentences”
- Content ko **sections mein todh ke** likhwāo

---

### 🟥 5. Not Testing Variations (Sirf pehli try pe rely kar lena)

**Problem:**

- Sirf **ek hi phrasing try karte hain** aur soch lete hain best ho gaya

**Result:**

- Output inconsistent ya average hota hai

**Solution:**

- **Alag wordings, examples, formats** try karo
- Dekho kis style mein best result aata hai

---

## 🧠 Roman Urdu Summary

```
Prompt likhte waqt agar hum vague, contradictory, ya overloaded instructions de dein
to model confuse ho jaata hai.

Is liye:
- Clear likho
- Ek time par ek hi cheez demand karo
- Lambi restrictions mat do
- Token/length ka dhyan rakho
- Aur hamesha multiple tries karke best select karo
```
