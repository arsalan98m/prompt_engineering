## 🧩 2. Context Management (Baat-cheet ka context manage karna)

### 💡 Matlab:

Jab aapka **AI ke saath conversation lamba** ho jaata hai, to AI kabhi kabhi **pehle wali baatein bhool jaata hai**
ya **confuse** ho jaata hai ke baat kis stage tak pahunch chuki hai.
Is liye “context manage karna” zaroori hota hai — taake model har time **sahi background** ke sath kaam kare.

---

### ⚙️ Iska kaam kya hai:

Context management ka matlab hai:

1. **Purani baatein summarize karna**
2. **System message ka sahi istemaal karna**
3. **Badi tasks ko chhoti chhoti parts mein todhna**

---

### 🧠 1. Summarize Previous Context (Pehli baatein short mein yaad karwana)

Agar AI lambi chat mein pehle ka context bhool raha ho,
to aap usay short summary de sakte ho taake usay yaad rahe ke kya discuss hua tha.

**Example:**

> “Pichli chat mein humne perfume website ke ads strategy discuss ki thi,
> ab batao usi strategy ke liye headlines likho.”

Is tarah AI ko yaad rahta hai ke woh kis background mein jawab dena hai.

---

### ⚙️ 2. Use System Messages Effectively (AI ka role sahi set karna)

System message ek **instruction hota hai** jo AI ke behavior ko set karta hai.
Is se AI ko maloom hota hai ke usay kis role mein kaam karna hai.

**Example:**

> “You are a marketing expert who writes creative ad copy.”
> “Tum ek coding mentor ho jo beginner ko JavaScript samjhata hai.”

Is se AI **ek fixed role adopt** karta hai aur har jawab usi style mein deta hai.

---

### 🧩 3. Break Complex Tasks into Smaller Parts (Bari task ko chhoti steps mein todhna)

Agar aap ek hi prompt mein bohot complex kaam de dete ho,
to AI confuse ho sakta hai.
Is liye task ko **step by step** todhna behtar hota hai.

**Example:**
❌ Galat:

> “Ek complete perfume website ke liye ad likho, targeting strategy banao aur visuals bhi suggest karo.”

✅ Sahi:

> Step 1: “Ad copy likho”
> Step 2: “Targeting strategy suggest karo”
> Step 3: “Visual ideas do”

Is tarah AI har step pe **focused aur accurate** jawab deta hai.

---

### 🧠 Roman Urdu Summary:

```
Context manage karne ka matlab hai ke AI ko confuse na hone do.
Iske liye:
- Pehle wali baat ko short mein summarize karo,
- System message se AI ka role set karo,
- Aur badi task ko chhoti chhoti parts mein todho.
```

---

### ✅ Real-Life Example:

Agar aap ek lamba project plan AI se likhwa rahe ho,
to har stage pe pehle short summary likho:

> “Ab tak humne goals likh liye hain, ab timeline par kaam karte hain.”

Yeh chhoti si cheez AI ke responses ko **consistent aur accurate** bana deti hai.
