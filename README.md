# hackathon-5

# 1️⃣ Docs ka asal matlab kya hai? (Big Picture)

Docs tumhein ye keh rahi hain:
**"Ek real company ke liye AI customer support employee banao jo production-ready ho."**

Ye normal chatbot nahi hai. Ye hai Digital FTE (Full-Time Employee) 👇
* 24/7 kaam kare
* Thousands customers handle kare
* Rules follow kare
* Data save kare
* Jab zarurat ho → human ko involve kare

---

# 2️⃣ Business problem kya hai? (Kyun banana hai)

Socho ek SaaS company hai:
* Roz 1000+ customer messages
* Support team thak chuki
* Late replies → customers gussa

Company chahti hai:
✅ AI 80% cases handle kare ✅ Humans sirf complex cases dekhein ✅ Cost kam ho ✅ Response fast ho

Is liye AI Employee banana hai.

---

# 3️⃣ Tumhara AI employee kya-kya karega?

Docs ke mutabiq AI ko ye skills aani chahiye:

🧠 **Understanding**
* Customer ka message samjhe
* Intent pehchane (help, complain, refund, etc.)

📚 **Knowledge**
* Product docs se sahi jawab dhoonde
* Knowledge base use kare

🗣️ **Communication**
* Professional tone
* Polite + calm
* Gusse wale customer ko shant kare

🎫 **Operations**
* Ticket banaye
* Conversation history yaad rakhe
* Sab kuch database me save kare

🚨 **Intelligence**
* Ye samjhe ke:
   * "Ye case mere bas ka nahi"
   * "Isay human ko bhejna chahiye"

---

# 4️⃣ Customer AI se baat kahan karega?

Docs me 3 entry points hain:

1️⃣ **Web Support Form (Mandatory)**
* Website ka form
* Name, Email, Message
* Tum Next.js / React me banao ge

2️⃣ **Email (Gmail)**
* Customer email bheje
* AI auto reply kare

3️⃣ **WhatsApp**
* Customer WhatsApp kare
* AI WhatsApp reply kare

➡️ Teeno jagah se message aaye, backend ek hi hoga.

---

# 5️⃣ AI ka dimaag kaise kaam karega? (Agent Model)

Docs kehti hain AI ko Agent banao, simple chatbot nahi.

🔰 **Stage 1 – Incubation**
* Prompts test karo
* Rules samjho
* AI ko training do

🚀 **Stage 2 – Specialization**
* Proper backend
* Tools + memory
* Real workflows

Matlab: AI sirf reply nahi deta, AI sochta hai ke pehle kya karna hai.

---

# 6️⃣ Database = Tumhara CRM

Docs clear kehti hain:
**"Tumhara PostgreSQL hi tumhara CRM hoga."**

Is ka matlab:

Tables hongi:
* `customers` → user ka data
* `conversations` → kab baat hui
* `messages` → kya kaha
* `tickets` → problem kya hai
* `knowledge_base` → AI ki book
* `metrics` → performance stats

➡️ Har cheez record hogi (real company style).

---

# 7️⃣ Sab se important cheez: System Flow

Ye poora system ka flow hai:

```
Customer
   ↓
Web / Email / WhatsApp
   ↓
FastAPI (message receive)
   ↓
Kafka (queue me daalo)
   ↓
Worker (process kare)
   ↓
AI Agent (decision + tools)
   ↓
Database (save everything)
   ↓
Customer ko reply
```

**Kafka kyun?**
* Agar 1000 messages aik sath aa jayein
* System crash na ho
* Sab orderly process ho

---

# 8️⃣ AI Agent SDK ka role

Docs yahan bohat clear hain 👇

AI function call nahi, AI agent hai jo bolega:
"Pehle history dekho" "Phir knowledge base search karo" "Agar gussa hai → escalate" "Ticket banao" "Reply bhejo"

AI ke paas tools hongay:
* `create_ticket`
* `search_knowledge`
* `get_customer_history`
* `escalate_to_human`
* `send_response`

---

# 9️⃣ Escalation rules (bohat important)

AI har cheez ka jawab nahi de sakta.

Docs kehti hain agar ye ho:
❌ Pricing ❌ Refund ❌ Legal issue ❌ Bohat gussa customer

👉 Human support ko bhejo

Ye real company rule hota hai.

---

# 🔟 Testing & Deployment (Judges yahan focus karte hain)

Docs ka kehna:
* System 24 ghante chalay
* Server restart ho
* Load aaye
* Phir bhi system zinda rahe

Is liye:
* Docker
* Kubernetes
* Auto scaling
* Load testing

---

# 🏆 Hackathon ka asal goal

Docs ka hidden message ye hai:

❌ Sirf AI bana ke dikhaana kaafi nahi ✅ AI ko production system bana ke dikhao

Judges dekhenge:
* Ye demo hai ya real system?
* Scale hota hai?
* Failure handle karta hai?

---

# 🧠 One-line summary (yaad rakhne ke liye)

**Tumhein ek real SaaS company ka AI customer support employee banana hai jo production-ready ho.**

---

# 1️⃣ Docs khud step-by-step hain

Docs ne clearly define kiya hai:
* pehle CRM schema
* phir DB layer
* phir API
* phir channels
* phir OpenAI Agent SDK
* phir worker
* phir infra

Agar tum skip karte ho → system toot jata hai.

---

# 2️⃣ AI Agent bina foundation ke kaam nahi karta

Agar:
* DB nahi
* history nahi
* tickets nahi

to agent:
* context nahi samjhega
* escalation galat karega

Is liye foundation pehle.

---

# 3️⃣ Claude Code ka best use step-by-step hi hota hai

Claude:
* ek step me focus karta hai
* kam tokens use karta hai
* kam hallucination karta hai

Ek baar me full system mangoge → ❌ wrong code ❌ docs se bahar cheezein ❌ debugging nightmare

---

# ✅ Step-by-step ka real faida (hackathon POV)

| Cheez | Step-by-step |
|-------|-------------|
| Docs alignment | ✅ perfect |
| Token usage | ✅ low |
| Bugs | ✅ kam |
| Debugging | ✅ easy |
| Judge confidence | ✅ high |
| Final score | 🔥 high |

---

# 🧭 Correct working rhythm (ye follow karo)

```
STEP
↓
Claude se code
↓
Local run
↓
Error?
  → Claude ko do
  → Fix
↓
Approved
↓
Next step
```

Is rhythm me:
* 48 hrs ka kaam → 15–20 hrs
* stress kam
* confidence high

---

# 🔴 Sabse bari ghalti (avoid this)

❌ "Claude poora project bana do" ❌ "skip step 1, seedha agent bana do" ❌ "baad me fix kar lenge"

Docs is cheez pe marks kaat dete hain.

---

# 🏆 Hackathon winner mindset

Judges yeh nahi dekhte:
**"AI chal raha hai?"**

Wo yeh dekhte hain:
**"System design samjha hai ya nahi?"**

Step-by-step approach ye proof deta hai.

---

# 🟢 STEP 0 — Claude ko samjhana: "Tum kaun ho aur kya karna hai"

❓ **Ye step kyun zaroori hai?**

Agar Claude ko role clear nahi doge to:
* wo demo code banayega
* docs ignore karega
* shortcuts lega

Isliye pehle identity + discipline set karni hoti hai.

## ✅ PROMPT 0 (Claude ko dena hai)

```
You are Claude Code acting as a senior production engineer.

We are building a real-world hackathon project.
This is NOT a demo and NOT a tutorial.

Rules:
- Work strictly step by step.
- Follow my instructions exactly.
- Do not skip steps.
- Do not generate the full project at once.
- Keep responses concise and professional.
- After each step, stop and wait for my approval.

Confirm when you understand.
```

🔍 **Is prompt se kya hoga?**
* Claude slow + correct mode me aa jayega
* Token waste kam hoga
* Wo bina bole next step nahi karega

👉 Expected reply: "I understand. Ready to proceed."

Tum bas bolo: **Good. Next step.**

---

# 🟢 STEP 1 — Project ka "Big Picture" set karna

❓ **Ye kyun?**

Claude ko pata hona chahiye:
* kya system hai
* kya allowed hai
* kya NOT allowed hai

## ✅ PROMPT 1 (System Context)

```
Project: Customer Success Digital FTE

Goal:
Build an AI employee that handles customer support messages.

Channels:
- Web Support Form (required)
- Gmail
- WhatsApp

Core stack (fixed):
- Python
- FastAPI
- PostgreSQL (this IS the CRM)
- OpenAI Agent SDK
- Kafka
- Docker + Kubernetes
- Next.js (only support form)

System flow:
Customer → Channel → FastAPI → Kafka → Worker → OpenAI Agent SDK → PostgreSQL → Reply

Do not add or remove components.
Acknowledge when ready.
```

🔍 **Is se kya hoga?**
* Claude architecture lock kar lega
* Wo random tech (Redis, Mongo, etc.) nahi dalega
* Docs ke bahar nahi jayega

---

# 🟢 STEP 2 — Docs ka order force karna (MOST IMPORTANT)

❓ **Ye kyun?**

Docs ke marks order pe depend karte hain. Is step ke baghair Claude ghalat jagah se start karega.

## ✅ PROMPT 2 (Docs Order)

```
We will follow the documentation order strictly:

Step 1: PostgreSQL CRM schema
Step 2: Async database connection layer
Step 3: FastAPI project structure
Step 4: Channel intake handlers (Web, Gmail, WhatsApp)
Step 5: OpenAI Agent SDK implementation
Step 6: Kafka worker (message processor)
Step 7: Ticket lifecycle and escalation
Step 8: Metrics and logging
Step 9: Docker setup
Step 10: Kubernetes manifests
Step 11: E2E and load tests

Never move ahead unless I approve.

Confirm and wait.
```

---

# 🟢 STEP 3 — Ab asal kaam shuru hota hai (Database / CRM)

❓ **Sabse pehle database kyun?**

Kyun ke:
* customer
* ticket
* message
* history

sab yahin store hota hai. AI bhi bina data ke kuch nahi.

## ✅ PROMPT 3 (REAL START — Step 1 from docs)

```
Start Step 1.

Create PostgreSQL schema.sql for the CRM system.

Requirements:
- Tables:
  customers
  customer_identifiers
  conversations
  messages
  tickets
  knowledge_base
  channel_configs
  agent_metrics
- UUID primary keys
- timestamps with timezone
- JSONB where needed
- vector column for knowledge_base embeddings
- indexes for performance

Generate only schema.sql.
After that, briefly explain what each table is for.
Then STOP.
```

🔍 **Is prompt se kya hoga?**

Claude:
* tumhara CRM design karega
* hackathon ke sab marks yahin cover hote hain
* future steps (agent, worker) isi pe depend karte hain

👉 Expected output:
* `CREATE TABLE ...`
* short explanation
* "Waiting for approval"

---

# 🧭 Tumhara role yahan

Tum:
1. Schema samajhne ki koshish
2. Agar samajh aa jaye → bolo:

```
Approved. Move to Step 2.
```

3. Agar confusion ho → yahin poochho

---

# 🟢 AAGE KYA HOGA? (preview)

Agar tum bolo Approved, next main tumhein:
* Step 2: Database connection layer
* async SQLAlchemy
* env variables
* connection pooling

phir FastAPI, phir Agent SDK, phir Kafka, phir Web Form.

---

# 🧠 Final reassurance (important)

Mohsin, is flow me:
* ❌ kaam kharab nahi hoga
* ❌ shortcuts nahi honge
* ✅ real production system banega
* ✅ hackathon docs 100% follow hongi

Tum sirf ek kaam karo: 👉 **Har step pe ruk kar samjho.**
