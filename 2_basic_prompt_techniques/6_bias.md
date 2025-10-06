## 🧠 Biasness (Bias) — Simple Explanation

**Biasness ka matlab hota hai:**

> Jab koi model (ya insaan) **har cheez ko ek hi nazariye se dekhne lage**,
> chahe situation ya data different hi kyun na ho.

Yani jab model ka output **ek side pe jhuk jaaye (lean ho jaaye)**,
aur **har baar wahi pattern repeat kare**, to isay **bias** kehte hain.

---

### 💡 Example (Movie Review Context)

- Aap model ko ek horror movie ka review example dete hain.
- Ab jab aap usse koi sci-fi ya action movie ka review likhwate hain,
  to bhi woh **horror jaisi tone** mein likh deta hai.

📝 Yahan model ne har genre ko **same nazariye (horror tone)** se dekhna shuru kar diya —
yehi **biasness** hai.

---

### 💡 Real-Life Analogy (Samajhne ke liye)

Socho koi banda sirf horror movies dekh kar bada hua hai.
Ab usse koi romantic ya comedy movie bhi dikhao,
to woh har movie mein bas jump scare aur ghosts hi dhoondhne lage 😅

Yeh uska **bias** hai — woh har cheez ko apni purani soch se judge kar raha hai.

---

## 📌 Prompting ke Context Mein Biasness

Prompt engineering mein biasness tab hoti hai jab:

- Aap sirf **ek hi type ke examples** dete hain (One-Shot ya single-genre)
- Model har new input ko bhi **usi type jaise treat** karne lagta hai
- Output **diverse ya context-specific nahi hota**

**Solution:**

- `Few-Shot Prompting` mein **diverse examples** dena
- `System Prompt` mein explicitly batana ke har genre/style alag treat karna hai
