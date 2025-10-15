## 📊 4. Common Evaluation Metrics (AI Output ko Judge karne ke Scale)

**Meaning (Asaan lafzon mein):**
Jab aap AI ke outputs ko evaluate karte ho, to aapko kuch **standard metrics (measures)** chahiye hote hain —
jinke zariye aap objectively dekh sako ke **prompt achha perform kar raha hai ya nahi.**

Yani har output ko bas “acha” ya “bura” na kaho —
balki har ek ko **specific scale par score karo.**

---

### ⚖️ 1. Consistency (Ek jaisa output aana)

**Matlab:**
Agar aap **same prompt** baar baar chalate ho,
to kya AI **same ya milta-julta** answer deta hai?

📝 **Example:**
Prompt: “Summarize this paragraph in one line.”

- Try 1 → Gives a one-line summary ✅
- Try 2 → Gives a 3-line summary ❌
- Try 3 → Gives 1-line but changes meaning ❌

**Interpretation:**
Low consistency = AI unreliable
High consistency = prompt stable and well-written

**Tip:**
“Temperature” setting ko low (0–0.3) rakhne se consistency improve hoti hai.

---

### 🧭 2. Following Instructions (Directions pe amal karna)

**Matlab:**
Kya AI ne **wohi kiya** jo aapne prompt mein likha tha?
Ya kuch apni marzi se alag kar diya?

📝 **Example:**
Prompt: “List 3 pros and 3 cons of online learning.”
❌ Output: Sirf pros diye (instruction ignore)
✅ Output: Proper 3 pros aur 3 cons diye (instruction follow ✅)

**Tip:**
Prompt likhte waqt clear format aur count mention karna zaroori hai.

---

### 💡 3. Creativity (Naye aur interesting ideas dena)

**Matlab:**
Kya output **unique aur engaging** hai — ya bas boring aur predictable?

📝 **Example:**
Prompt: “Write a birthday wish for a friend who loves space.”
❌ “Happy Birthday, have a great day!” (Too generic 😴)
✅ “May your year orbit around happiness and rocket toward success!” (Creative 🚀)

**Tip:**
Creative tasks (poetry, storytelling, marketing) ke liye high temperature (0.7–1.0) helpful hota hai.

---

### 📚 4. Factual Accuracy (Maloomaat ki sachai)

**Matlab:**
Kya AI ne jo likha wo **sach aur verify kiya ja sakta hai**?
Yeh metric factual tasks ke liye sabse zaroori hai.

📝 **Example:**
❌ “The sun rises in the west.” (Factually wrong)
✅ “The sun rises in the east.” (Factually correct ✅)

**Tip:**

- Factual tasks ke liye reliable sources ya “verify karo” instructions zaroor do.
- Agar confusion ho to “Add sources or citations” likho prompt mein.

---

### 🧠 Roman Urdu Summary

```
AI ke outputs ko evaluate karne ke 4 common metrics:
1. Consistency — Har baar same prompt ka similar result?
2. Following Instructions — AI ne directions follow ki?
3. Creativity — Output unique aur engaging hai?
4. Factual Accuracy — Jo likha hai wo sahi hai?

In metrics se aap objectively judge kar sakte ho ke
prompt ka result useful hai ya improvement chahiye.
```
