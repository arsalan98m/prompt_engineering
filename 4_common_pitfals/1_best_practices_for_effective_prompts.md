## 💡 Best Practices for Effective Prompts

Yeh woh **golden rules** hain jo aapko prompts likhte waqt follow karni chahiyein,
taake AI se **clear, consistent aur useful** jawab milein.

---

### 🟢 1. Be Specific and Clear (Bilkul wazeh raho)

**Problem:** Agar aap bas “dogs ke baare mein likho” keh do, to AI confuse ho jaata hai ke kis angle se likhe.

❌ **Bad Prompt:**

```
Write about dogs.
```

✅ **Good Prompt:**

```
Write a 300-word informative article about the health benefits of owning a dog,
focusing on mental health, physical activity, and social connections.
Use a friendly, accessible tone for general readers.
```

👉 **Tip:**

- Hamesha **kis topic**, **kis length**, **kis tone**, aur **kis audience** ke liye likhna hai — sab batao.

---

### 🟢 2. Use Action Verbs (Kaam batane wale lafz use karo)

AI ko clear **kaam ke shabd** do — jaise:

👉 **Power Verbs:**

- **Analyze, Compare, Create, Describe, Evaluate**
- **Extract, Generate, List, Rank, Summarize**
- **Translate, Write, Explain, Classify**

⚡ Example:
❌ “Tell me about this data”
✅ “Analyze this data and summarize the top 3 trends.”

---

### 🟢 3. Provide Examples When Possible (Misaal do)

- Jab aap ek **example** dete hain, AI ko **expectation** clear ho jaati hai.
- Example ≈ “Yeh dekho, isi tarah ka answer chahiye.”

---

### 🟢 4. Structure Your Prompts (Prompt ko format karo)

Prompt ko **tidy structure** mein likho:

```
Task: [Kya karna hai]
Context: [Background info]
Format: [Output kis shape mein chahiye]
Example: [Sample output agar hai]
```

👉 **Fayda:** AI ko samajhne mein aasani hoti hai, aur output bhi neat milta hai.

---

### 🟢 5. Use Instructions Over Constraints

(_Positive bolo, “don’t” lists na banao_)

❌ **Avoid:**

```
Write an email but don’t make it too long or too informal or too detailed.
```

✅ **Better:**

```
Write a professional email summarizing the key points from our meeting.
```

👉 **Tip:**
Zyada “don’t do this, don’t do that” likhne se AI confused ho jaata hai.
Behtar hai **seedha bolo kya chahiye.**

---

### 🟢 6. Control Output Format (Output ka shape specify karo)

Agar aapko output kisi specific style ya structure mein chahiye, to clearly likho:

```
Return your answer as a JSON object:
{
  "main_idea": "string",
  "supporting_points": ["string", "string"],
  "confidence_level": "high/medium/low"
}
```

👉 Is se AI galat format mein reply nahi karega.

---

### 🟢 7. Use Variables for Reusability (Prompts ko flexible banao)

Prompt ko aise likho ke baar-baar use kar sako:

```
Role: You are a {expertise} expert
Task: Analyze the {document_type} and provide recommendations for {target_audience}
Context: This is for a {industry} company with {company_size} employees
```

👉 Sirf curly braces {} ke andar values change karke prompt dobara use kar sakte ho.

---

### 🟢 8. Iterate and Document (Try, Test, Save)

- Sirf pehli attempt par na ruk jao
- **Alag-alag phrasings try karo** aur dekho kaunsa best kaam karta hai
- **Jo prompt acha chalta hai usay save kar lo** future ke liye

---

## 🧠 Roman Urdu Summary

```
Achhi prompt = clear + specific + structured + example ke sath.

AI ko confuse na karo, use action verbs do, output ka format batao,
aur test karke best prompt save kar lo.
```
