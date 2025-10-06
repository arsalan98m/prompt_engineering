## 🧠 Self-Consistency Prompting — Kya hoti hai?

**Definition:**
Self-Consistency ek aisi prompting technique hai jisme aap **model se ek hi question ko multiple baar solve karwate hain** —
aur phir **sab answers ko compare karke jo answer sabse zyada baar repeat hua ho usay final maan lete hain.**

📌 Simple words mein:

> “Ek hi question ko 3–5 tareeqon se solve karwao,
> phir dekho sab se common answer kya hai — wahi final hoga.”

---

## 💬 Example

```
Question: If a store offers a 20% discount on a $50 item, what is the final price?

Generate 3 different reasoning paths for this question and select the most consistent answer.

Path 1:
20% of $50 = 10 → $50 - $10 = $40

Path 2:
80% of $50 = 0.80 × 50 = $40

Path 3:
0.20 × $50 = $10 → $50 - $10 = $40

Most common answer: $40
```

**Result:**
Teeno different reasoning paths ne same answer diya — `$40`
→ iska matlab yeh answer reliable hai ✅

---

## 💡 Roman Urdu Explanation

```
Kabhi kabhi model sirf ek baar soch kar answer deta hai
aur galti kar deta hai (galat logic ya calculation laga deta hai).

Self-Consistency main hum usay kehte hain ke:
"Is sawal ko 3 ya 5 baar alag tareeqon se soch kar solve karo."

Phir hum dekhte hain:
- Har reasoning ka final answer kya aya
- Jo answer sabse zyada baar aya usay choose kar lete hain

Yani agar kisi ek reasoning mein galti bhi ho jaaye,
to baaqi reasoning se correct answer confirm ho jaata hai.

Is tarah accuracy aur reliability dono improve hoti hain.
```

---

## ⚙️ Kab Use Karni Chahiye

- Jab problem **complex** ho
- Jab **logical reasoning, math, ya analysis** required ho
- Jab **Chain of Thought (step-by-step)** already use kar rahe ho
- Jab **high confidence output** chahiye

---

## ⚡ Best Practices

- Question ko 3–5 baar alag phrasing mein poochho
- Har baar **step-by-step (CoT)** reasoning likhwao
- End mein **most common answer** select karo
- Is tarah **random galtiyan** avoid ho jaati hain

---

## ⚖️ CoT vs Self-Consistency

| Chain of Thought (CoT)         | Self-Consistency                                |
| ------------------------------ | ----------------------------------------------- |
| 1 baar solve karta hai (steps) | Multiple baar solve karta hai (different paths) |
| Reasoning slow karta hai       | Reasoning + reliability dono ensure karta hai   |
| Galti hone ka chance zyada     | Galti hone ka chance kam ho jaata hai           |

---

## 📌 Roman Urdu Summary

```
Self-Consistency main model se ek hi question ko
alag-alag tareeqon se solve karwa kar
jo sabse zyada baar repeat hone wala answer hota hai
usay final maana jaata hai.

Yeh technique accuracy aur confidence dono improve kar deti hai.
```
