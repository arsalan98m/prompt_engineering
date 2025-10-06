## 🎯 Scenario: Writing Movie Reviews (with Style)

**Task:**
Aap ek movie review site chala rahe hain. Aap chahte hain ke model aapki website ke writing style mein review likhe.

Har baar koi **nayi movie (different genre)** aati hai — jaise _The Conjuring_ (Horror), _Interstellar_ (Science Fiction), _John Wick_ (Action).

---

## ⚡ One-Shot Prompting — (Problematic in Multi-Genre Case)

**Prompt Example:**

```
Write review for the requested movie:
Movie Name: The Conjuring

Here is a sample Movie review to adopt our writing style:
"The eerie atmosphere and chilling sound design kept me on the edge of my seat."

Write review for the requested movie:
Movie Name: Interstellar

```

📝 Roman Urdu Explanation:

```
Yahan humne sirf ek example diya hai (jo horror genre ka tha).
Ab model samajh gaya ke likhne ka style kaisa hai — lekin woh yeh bhi
maan lega ke yeh style har movie pe apply hoga.

Agar next baar aap usay 'Interstellar' (Science Fiction) ka review likhne
bolo, tu woh horror jaisa creepy tone mein likh dega, kyun ke usne sirf
ek hi genre ka example dekha hai.

To One-Shot tab theek hai jab:
- Sirf ek hi genre ki movies hain (jaise sirf horror site)
- Ya task simple hai aur genre matter nahi karta
Lekin agar genres mix hon to yeh confuse ho sakta hai.
```

---

## ⚡ Few-Shot Prompting — (Better for Multiple Genres)

**Prompt Example:**

```
Write review for the requested movie:

Here are sample reviews to adopt our writing style:

Movie: The Conjuring (Horror)
Review: "The eerie atmosphere and chilling sound design kept me on the edge of my seat."

Movie: Interstellar (Science Fiction)
Review: "A mind-bending journey through space and time, packed with emotion and wonder."

Movie: John Wick (Action)
Review: "Non-stop adrenaline with slick choreography and stylish gunfights."

Movie Name: The Conjuring
Review:
```

📝 Roman Urdu Explanation:

```
Yahan humne model ko 3 alag genres ke reviews diye hain —
horror, science fiction, action — aur sab ka style bhi similar rakha hai.

Ab model sirf writing style hi nahi seekhta, balkay yeh bhi samajh jata hai
ke har genre mein style thoda genre-specific adjust hota hai.

To jab aap 'The Conjuring' (horror) bolenge, to model horror jaisi tone mein likhega.
Aur agar 'Interstellar' bolenge, to sci-fi jaisi tone mein likhega.

Is tarah model:
- Website ka overall writing style bhi maintain karega
- Aur har genre ke mood ke hisaab se tone bhi adjust karega

Yeh hi power hai Few-Shot Prompting ki.
```

---

## ⚖️ One-Shot vs Few-Shot — Real Difference

|                     | One-Shot                            | Few-Shot                                  |
| ------------------- | ----------------------------------- | ----------------------------------------- |
| Examples            | 1 (single genre)                    | 3–5 (different genres)                    |
| Style Understanding | Sirf ek tone samajhta               | Har genre ka tone + common style samajhta |
| Risk                | Har review same tone mein likh dega | Har genre ke hisaab se tone change karega |
| Best For            | Ek hi type ki content               | Multiple genres/content types             |

---

✅ **Summary:**

- Agar aapki site sirf **ek genre** pe kaam karti hai → **One-Shot kaafi hai**
- Agar site pe **multiple genres** hain → **Few-Shot best hai** (har genre ka sample de kar style + tone dono sikhao)

```

```
