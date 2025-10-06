## 🧠 Step-Back Prompting — Kya hoti hai?

**Definition:**
Step-Back Prompting ka matlab hai ke pehle **ek general / broader question puchho**
aur uska answer use karo **specific problem solve karne ke liye.**

📌 Simple Words Mein:

> “Pehle model ko overall sochne pe majboor karo →
> phir us knowledge ko use karke specific kaam karwao.”

Is tarah model **context build kar leta hai**, aur **random guess** karne ke bajaye **well-structured answer** deta hai.

---

## 💬 Example 1 (UI Design)

```
User Input: What are the key principles of good user interface design?

LLM Response: Simplicity, consistency, clarity, user feedback, accessibility.

User Input: Now, using those principles, redesign this mobile app's login screen: [description]
```

**Result:**
Model pehle principles yaad kar leta hai → phir un principles ko apply karke design deta hai ✅

---

## 💬 Example 2 (Website Speed)

```
User Input: What are the key factors that generally affect website loading speed?

LLM Response:
- Server response time
- Image optimization
- Code efficiency
- Caching
- Third-party scripts

User Input: Using these factors, give me specific recommendations for an e-commerce website with heavy product images and multiple plugins.
```

**Result:**
Model pehle general knowledge recall karta hai → phir usay apply karta hai e-commerce website ke context mein.

---

## 💡 Roman Urdu Explanation

```
Kabhi kabhi jab hum model se directly koi complex task karwane ki koshish karte hain
to woh important points miss kar deta hai, ya surface-level jawab deta hai.

Step-Back Prompting main hum model ko pehle broader level pe sochnay par majboor karte hain.
Pehle usay general rules, principles, ya factors nikalne bolte hain.

Phir us general knowledge ko base bana kar specific problem solve karwate hain.

Is tarah:
- Answer structured hota hai
- Important points miss nahi hotay
- Reasoning strong ho jaati hai
```

---

## ⚙️ Kab Use Karni Chahiye

- Jab problem **complex aur multi-layered** ho
- Jab model **surface-level ya incomplete answers** de raha ho
- Jab **planning ya structured recommendations** chahiyein
- Jab **context pehle build karna ho** (jaise: UI design, SEO, strategy planning)

---

## 📌 Step-Back vs Direct Prompting

| Direct Prompting                      | Step-Back Prompting                                 |
| ------------------------------------- | --------------------------------------------------- |
| Seedha specific task puchte hain      | Pehle general context, phir specific task           |
| Chance hai ke important point miss ho | General context ensure karta hai ke kuch miss na ho |
| Shallow answer de sakta hai           | Deep, structured answer milta hai                   |

---

## 💡 Roman Urdu Summary

```
Step-Back Prompting main model ko pehle "peeche ja kar sochne" par majboor kiya jata hai.
Pehle usay general principles ya background nikalne ke liye bola jata hai,
phir usi knowledge ko use karke specific kaam solve karwaya jata hai.

Yeh model ko zyada logical aur complete answer dene mein help karta hai.
```
