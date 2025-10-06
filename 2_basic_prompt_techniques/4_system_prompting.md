```
Humne apni journey start ki `Zero-Shot` se.
Humne dekha ke `Zero-Shot` hamari requirement poori nahi kar raha tha,
kyun ke hume sirf result nahi chahiye tha balkay specific writing style bhi chahiye tha.

Phir hum `One-Shot` par aaye — jahan humne ek single example diya.
Yahan model ne style thoda adopt kar liya aur kaam theek hone laga,
lekin abhi bhi kuch biasness maujood thi aur saare use-cases cover nahi ho rahe the.

Iske baad hum `Few-Shot` par aaye.
`Few-Shot` mein hum multiple examples dete hain — aur in examples ki quantity
hum apne data aur experimentation ke base par decide karte hain.
Start hum minimum se karte hain — 2 examples, phir 3, phir 4 ya 5.

Ab yahan ek important question aata hai:
Agar 5 examples ke baad bhi kaam nahi ban raha, to kya hume 6 ya 7 par jana chahiye?
Yani kya sirf examples barhate jana hi solution hai?

Yeh sochne wali baat hai — kyun ke prompt ka kaam sirf examples dena nahi hota,
balkay model ko sahi tarah sikhana hota hai.
To agar 5 examples se bhi output theek nahi aa raha,
to hume blindly 6 ya 7 par jump karne ke bajaye pehle apne prompt ko analyze karna chahiye.

Hum yeh dekhein ke kahin masla prompt ke structure, ya instructions mein to nahi?
Ab tak hum sirf examples ke zariye model ko sikha rahe the,
lekin kya examples ke ilawa koi aur tareeqa bhi hai model ko guide karne ka?

Yahan aata hai agla step — `System Prompting`.

`System Prompting` mein hum model ko clear context aur behavior guidelines dete hain.
Jaise ke:
- Tumhara role kya hai
- Tum kis tarah ke audience ke liye likh rahe ho
- Tumhari boundaries kya hain
- Tumhe kis tone ya style mein kaam karna hai

Yeh sab cheezein hum model ko sirf examples ke zariye nahi sikha sakte,
balkay explicitly usko instructions ke form mein batate hain.

Jaise pehle hum sirf yeh keh rahe the:
"Yeh 4 movie reviews hain, inko dekh kar style samajh lo aur naye movie ka review likh do."

Lekin `System Prompting` mein hum usse seedha keh dete hain:
"Tu ek professional movie reviewer ho, jo har genre ke hisaab se tone adjust karta hai,
aur har review concise, structured aur engaging likhta hai."

Is tarah model ko sirf examples hi nahi, balkay uske overall behavior ka context bhi mil jaata hai.

Yani summary yeh hai:
- Agar `Zero-Shot` kaam na kare → `One-Shot` try karo
- Agar `One-Shot` mein bhi biasness ho → `Few-Shot` karo (3–5 high-quality diverse examples)
- Aur agar `Few-Shot` ke baad bhi output weak ho → blindly examples barhane ke bajaye
  apni **instructions aur system prompting** improve karo.

Yeh approach zyada effective hoti hai,
kyun ke LLM human jaise intelligent nahi hotay —
wo sirf next word predict karte hain, is liye unko clear aur structured instructions chahiye hoti hain.
```

Perfect! 💯
Ab main aapko **Few-Shot Prompting** ke liye **System Prompt + User Prompt** ka proper structure bana kar deta hoon, taki aap students ko real-life style mein samjha sako ke dono cheezen alag hoti hain —

Main **same scenario use kar raha hoon jo hum pehle use kar chuke hain (Movie Review — multiple genres)**
Taake continuity bhi rahe aur clarity bhi mile ✅

---

## 🎬 Scenario: Movie Review Website (Different Genres)

**Goal:**
Model ko har genre (Horror / Sci-Fi / Action) ke hisaab se tone adjust karte hue review likhna hai,
aur overall site ka writing style maintain karna hai.

---

## ⚙️ System Prompt

_(Yeh woh part hota hai jo model ko overall role, behavior, aur context set karta hai)_

```
You are a professional movie reviewer for a popular film critique website.
Your writing style is engaging, descriptive, and concise.
Always match your tone according to the movie's genre:
- Horror → dark, suspenseful, eerie tone
- Science Fiction → curious, imaginative, futuristic tone
- Action → energetic, thrilling, fast-paced tone

Follow these rules:
- Write 3–4 sentences per review
- Mention one strength and one weakness of the movie
- Use a consistent and polished writing style
```

---

## 💬 User Prompt (Few-Shot Prompting Style)

_(Yeh woh part hota hai jo actual task + examples deta hai)_

```
Here are some sample reviews to show our writing style:

Movie: The Conjuring (Horror)
Review: "The eerie atmosphere and chilling sound design kept me on the edge of my seat,
though the story followed a familiar haunted-house formula."

Movie: Interstellar (Science Fiction)
Review: "A mind-bending journey through space and time, packed with emotion and wonder,
even if its complex science can feel overwhelming at times."

Movie: John Wick (Action)
Review: "Non-stop adrenaline with slick choreography and stylish gunfights,
though the plot remains quite predictable."

Now write a review in the same style for this movie:

Movie: The Martian (Science Fiction)
Review:
```

---

## 📌 Samajhne ke liye (Roman Urdu Explanation)

```
Yahan System Prompt ne model ko bataya:
- Tumhara role kya hai (professional reviewer)
- Tumhara style kaisa hoga
- Har genre ke hisaab se tone kaisi honi chahiye
- Aur review ka structure kaisa hoga

Phir User Prompt ne:
- 3 sample reviews diye (Few-Shot)
- Har genre ka ek sample diya
- Phir nayi movie di jiska review likhna hai

Is tarah model ko dono cheezein mil gayin:
System Prompt → context aur rules
User Prompt → pattern aur examples

Result: Har genre ke hisaab se correct tone + consistent writing style.
```
