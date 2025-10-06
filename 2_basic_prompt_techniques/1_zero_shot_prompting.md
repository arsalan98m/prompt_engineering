# Fundamentals of Prompt Techniques

### 1. Zero-Shot Prompting

The simplest approach—just ask directly without examples.

**Example:**

```
Classify this movie review as positive, negative, or neutral:
"The film was visually stunning but the plot felt rushed."
```

**When to use:**

- Simple, well-defined tasks
- When the model has clear knowledge of the domain
- Quick one-off requests

### 🧠 Zero-Shot Prompting (Roman Urdu mein asaan tareeqe se samajhaya gaya)

Zero-Shot Prompting sab se simple strategy hoti hai. Isme aap model ko **seedha task de dete hain bina koi misaal (example) diye hue.**

Aap bas usko yeh batate hain ke:

> "Yeh kaam kar do, yeh domain hai, aur mujhe bas result chahiye."

Isme koi extra context, training data, ya examples dene ki zaroorat nahi hoti.

---

### 💡 Roman Urdu Explanation (Improved)

```
Hamari sab se pehli technique hoti hai `Zero-Shot Prompting`. Iska matlab hai
ke jo kaam aap model se karwana chahte hain, usay seedha keh do — bina
kisi misaal ya sample diye.

Jaise agar aap keh dein: "Yeh movie review hai, mujhe batāo ke yeh positive hai,
negative hai ya neutral."

Yahan model ko samajhne ke liye kisi extra explanation ya training ki zaroorat
nahi hoti. Kyun? Kyun ke yeh simple aur well-defined task hai. Model apni
pehle se seekhi hui knowledge use karke answer de deta hai.

Is tarah ke tasks mein aapko sirf seedha sawal karna hota hai. Jaise:
- "Yeh message check karo, koi grammar mistake to nahi?"
- "Is text ka mujhe reply likh do."
- "Yeh review positive hai ya negative?"

In sab cheezon ke liye aap `Zero-Shot Prompting` use kar sakte hain.
```

---

### 📝 Kab Use Karain?

- Jab task **simple aur clear** ho
- Jab domain ka knowledge model ko already ho
- Jab aapko sirf **quick answer** chahiye
