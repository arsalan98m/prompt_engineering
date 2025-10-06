# LLM Configs

# Output Length/maxTokens

kya jo main `LLM` use kar raha hoo yeh maximum kitny tokens dy sakta hai acha `Gemini` k
case main maximum 55000 tokens hain tu output length kiya hai k bhai kitny tokens main
apny pass produce karny wala hoo output k andar maximum

# Reasoning/Thinking mode

Thinking k jo tokens hain na apky pass yeh apky output tokens main hi count hoty hain
jab bhi ap thinking on karo gy tu apky pass thinking arahi hoti hai ab yeh thinking
ap k final response ka hissa nahi hai jo user ko nazar anay wala hai lekin iski cost
kaun pay karega apka system yeh count kaha py hongi, yeh count hongi ap k output
tokens k andar.

# Set thinking budget

`Set thinking budget` yeh by default `Gemini` main maximum 8000 set hota hai or yeh
har LLM ka different hota hai, minimum ap kitna kar sakty hain yeh apko decide karna
hai apny bola acha yaar tum socho lekin soochny k liyeh main tumhy ek time limit dy
raha huu aisa na hoo k tum 3 din tak soochty raho, tumhary liyeh theek hai tum 3
din tak sooch sakty hu but mery case main tumhy 2min tak sochna hai or kaam shrow
kardena hai tu is case ko handle karny k liyeh hamary pass `thinking budget` hai.

# Context window

Context window ka matlab yeh hai jo `input` main gaya or jo `output` main gaya usky
darmiyaan main jo `LLM` k pass data tha na usky maximum kitny `tokens` ho skaty hain
usko hum kehty hain `Context window` or yeh har `LLM` ki different hoti hai
