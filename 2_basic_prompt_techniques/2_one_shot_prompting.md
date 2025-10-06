### 2. One-Shot Prompting

Is approach mein aap **sirf ek example dete hain** taake model ko samajh aa jaye ke output kis format mein dena hai.

---

### 💬 Example

```
Translate English to French:

English: "Hello, how are you?"
French: "Bonjour, comment allez-vous?"

English: "Where is the library?"
French:
```

---

### 💡 Roman Urdu Explanation (Asaan aur Behtar)

```
`One-Shot Prompting` main hum model ko sirf ek misaal (example) dete hain,
taake model ko samajh aa jaye ke jawab kis format mein dena hai aur task ka
pattern kya hai.

Jaise yahan humne model ko pehle ek English sentence diya:
"Hello, how are you?"
aur uska French translation bhi diya:
"Bonjour, comment allez-vous?"

Ab jab hum doosra sentence dete hain:
"Where is the library?"
to model pehle example ko dekh kar samajh jata hai ke
isko bhi isi format mein translate karna hai.

Yeh technique tab use hoti hai jab:
- Task simple ho lekin aapko model ko output format sikhana ho
- Aap chahte hain ke model consistent style follow kare
- Ek hi example se model ko task ka pattern samajh aa jaye
```
