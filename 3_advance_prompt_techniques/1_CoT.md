## 🧠 Chain of Thought (CoT) Prompting — Step-by-Step Sochnay Wali Prompting

**Definition:**
Chain of Thought Prompting ka matlab hai model ko yeh kehna ke:

> "Jawab dene se pehle step-by-step socho."

Iska purpose hota hai ke model **jaldi final answer guess na kare**,
balkay **har choti reasoning step likh kar solve kare** — jaise insaan paper pe rough work karta hai.

---

## 💬 Example

```
Solve this step by step:
If I was 6 when my sister was half my age, how old is my sister when I'm 40?

Let me think through this step by step:
```

**Yahan model pehle reasoning likhega, phir final answer nikaalega.**

---

## 💡 Roman Urdu Explanation

```
Chain of Thought main hum model ko force karte hain ke
direct answer na de — pehle har step soch kar likhe.

Jaise math ya logic problems mein hota hai ke pehle
condition samajho, phir numbers compare karo,
phir formula lagao, phir final answer nikaalo.

Agar hum yeh na bolein ke "step by step socho",
to model guess kar deta hai aur galti kar sakta hai.

CoT model ke thinking process ko slow aur structured bana deta hai.
```

---

## ⚙️ Kab Use Karni Chahiye (Use Cases)

- Math ya arithmetic problems
- Logical reasoning tasks
- Complex analysis questions
- Multi-step workflows or planning tasks

---

## ⚡ Best Practices

- Prompt mein likhein: **"Let's think step by step"** ya **"Solve this step by step"**
- **Temperature = 0** rakhein taake reasoning consistent rahe (creative nahi ho)
- Final answer ko clearly separate karwaein (jaise: "Answer: \_\_\_")
- Har intermediate step likhne ka kehna na bhoolen

---

## 📌 CoT vs Normal Prompting

| Normal Prompting           | Chain of Thought Prompting         |
| -------------------------- | ---------------------------------- |
| Direct answer maangti hai  | Step-by-step reasoning maangti hai |
| Galti hone ka chance zyada | Accuracy zyada hoti hai            |
| Creative tone par focus    | Logical thinking par focus         |

---

## 💡 Roman Urdu Summary

```
Chain of Thought basically model ka "sochne ka tareeqa" control karta hai.
Yeh usay keh deta hai ke "pehle socho, phir jawab do".

Is se model reasoning tasks mein bohot accurate ho jaata hai.
```
