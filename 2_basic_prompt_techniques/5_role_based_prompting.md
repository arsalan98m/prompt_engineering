Perfect 💯 — ab main aapko **Role-Based Prompting (ya Role Prompting)** ko explain karta hoon, jese aap chahte hain — lekin **isse pehle wali journey** ko connect karte hue (Zero → One → Few → System → Role), taake students ko samajh aaye ke **kab yeh technique use hoti hai** aur **kyun yeh last resort hoti hai jab baaqi cheezein kaam nahi kar rahi hoti.**

---

## 🧠 5. Role-Based Prompting

_(Jab System Prompt bhi kaam na kare, tab)_

---

### 💡 Roman Urdu Explanation (Clear & Natural)

```
Ab maan lo ke humne `Zero-Shot` try kiya — sirf seedha task diya,
kaam nahi bana.

Phir `One-Shot` try kiya — ek example diya, style aa gayi lekin biasness aa gayi.

Phir `Few-Shot` kiya — 3-5 examples diye, model ne pattern seekh liya,
lekin har genre pe perfect result nahi aa raha tha.

Phir hum `System Prompting` pe aaye — model ko clear context,
audience, tone, aur behavior guidelines de di.
Phir bhi kabhi kabhi output off-track jaa raha hai.

To ab aati hai **Role Prompting** — yahan hum model ko sirf
rules hi nahi dete, **uski identity hi assign kar dete hain.**

Yani hum kehte hain:
"Ab tum yeh kaam karne wale insaan ho —
is field ke expert, is tarah sochne wale."

Yeh model ko ek mindset de deta hai,
jisse uska saara approach us role jaise ho jaata hai.

Yani yeh sirf "kaise likhna hai" nahi batata —
balkay "kaun likh raha hai" bhi batata hai.
```

---

### 🎬 Example: Movie Review (Role Prompting)

**System Prompt (optional / minimal):**

```
Act as a senior film critic who has 20+ years of experience reviewing films
from various genres and understands audience psychology deeply.
```

**User Prompt:**

```
Write a detailed review of the movie "The Conjuring".
Focus on atmosphere, narrative structure, acting, and emotional impact.
Make sure the tone reflects your experience as a seasoned critic.
```

📝 Result:
Model ab sirf style copy nahi karega,
balkay us role ke hisaab se soch kar likhega
— jaise koi real critic likhta hai (more depth, more analytical tone).

---

### 💼 Example: Software Scenario (Generic Use Case)

**Prompt:**

```
Act as an experienced software architect.
I need help designing a scalable web application
that can handle 1 million users.
What architecture patterns should I consider?
```

Yahan model **apne aap ko software architect samajh kar**
answer deta hai — sirf info nahi deta, balkay expert-level reasoning deta hai.

**Effective roles:**

- Subject matter expert (doctor, lawyer, teacher)
- Creative roles (writer, designer, poet)
- Analytical roles (data analyst, consultant)
- Communication styles (friendly tutor, formal advisor)

---

## 📌 Jab Role Prompting Use Karni Chahiye

- Jab model ko **real-world thinking ya decision-making style** adopt karani ho
- Jab **domain-specific expertise** chahiye
- Jab aapko **depth aur reasoning** chahiye (sirf format follow nahi)
- Jab **System Prompting + Examples bhi fail ho rahe ho**

---

## 🧠 Key Point

**System Prompting** model ko batata hai ke:

> "Tumhe kya karna hai, kis tarah karna hai"

**Role Prompting** model ko batata hai ke:

> "Tum **kaun** ho — aur us role jaise socho, behave karo"
