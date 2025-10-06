Perfect 💯 —
Ab main aapko **Role Prompting ka combined version** bana kar deta hoon jisme:

- **System Prompt** → model ka role, personality, style aur behavior set karega
- **User Prompt** → actual task + few-shot examples dega (taake style + context dono samajh aayein)

Yeh dono mil kar model ko pehle **role adopt karne** aur phir us role jaise **soch kar review likhne** mein madad denge ✅

---

## 🎬 Scenario: Movie Reviews (Multi-Genre)

**Goal:** Har genre ke hisaab se tone adjust karte hue professional reviewer jaise likhna.

---

## ⚙️ System Prompt (Role + Behavior + Context)

```
You are a senior film critic with over 20 years of experience reviewing films across all genres.
You write for an international movie magazine read by a wide, diverse audience.
Your tone must adapt based on the genre of the movie:

- Horror → suspenseful, dark, and eerie
- Science Fiction → imaginative, curious, and futuristic
- Action → energetic, thrilling, and fast-paced

Always follow these rules:
- Write 3–4 sentences per review
- Mention at least one strength and one weakness
- Keep reviews concise, engaging, and analytical like a real critic
```

---

## 💬 User Prompt (Few-Shot + New Task)

```
Here are a few sample reviews to show our writing style:

Movie: The Conjuring (Horror)
Review: "The eerie atmosphere and chilling sound design kept me on edge,
though the story followed a predictable haunted-house formula."

Movie: Interstellar (Science Fiction)
Review: "A mind-bending journey through space and time, full of wonder and emotion,
though its heavy scientific jargon may overwhelm some viewers."

Movie: John Wick (Action)
Review: "Non-stop adrenaline with slick choreography and stylish gunfights,
though the plot itself is fairly straightforward."

Now write a review in the same style for this movie:

Movie: The Martian (Science Fiction)
Review:
```

---

## 💡 Roman Urdu Explanation (Samajhne ke liye)

```
Yahan pe System Prompt ne model ko ek role de diya:
"Tum 20 saal experience rakhne wale senior film critic ho,
jo har genre ke hisaab se tone change karte ho,
aur audience ko analytical yet engaging review dete ho."

Phir User Prompt ne us role ko use karte hue kuch examples diye (Few-Shot),
aur ek nayi movie di jiska review likhna hai.

Is se model:
- Sirf style hi nahi seekhta
- Balkay us role ke mindset se sochta hai
- Har genre ke mood ke hisaab se tone adjust karta hai
- Aur professional reviewer jaisi depth laata hai

Yani yeh Role + System Prompting ka powerful combo hai 🔥
```
