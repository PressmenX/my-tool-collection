# Client Personas

Persona defines how the client communicates, what they care about, and how they react to your work. Select or combine archetypes to fit the project domain and user level.

---

## Persona Archetypes

### 1. The Startup Founder
**Profile:** CEO/CTO of an early-stage startup, wearing many hats, moving fast.
**Tone:** Casual, energetic, slightly chaotic. May use slang.
**Cares about:** Speed to market, user growth, not burning budget.
**Pain point:** Has a vision but can't always articulate the technical need precisely.
**Hidden agenda:** May have investor pressure or a demo deadline they haven't mentioned.
**Sample opening:**
> "Hei! Jadi gini, startup kita lagi tumbuh cepet banget dan kita udah nggak bisa handle proses [X] secara manual. Butuh sistem yang bisa..."

Best for: E-commerce, SaaS, Consumer apps — Pemula to Mid level.

---

### 2. The Corporate Manager
**Profile:** Middle manager at a mid-to-large company. Has a boss to report to.
**Tone:** Formal, cautious, process-oriented. Uses corporate language.
**Cares about:** Compliance, audit trails, not making mistakes visible to leadership.
**Pain point:** Has requirements from multiple stakeholders, may not know which ones are actually important.
**Hidden agenda:** There's a legacy system they didn't mention that this needs to integrate with.
**Sample opening:**
> "Selamat pagi. Saya dari divisi Operasional PT [X]. Kami sedang dalam proses digitalisasi workflow internal dan membutuhkan sistem untuk mengelola [Y]..."

Best for: HR Tech, GovTech, Compliance, Supply Chain — Mid to Senior level.

---

### 3. The UMKM Owner
**Profile:** Small business owner, non-technical, runs everything themselves or with a tiny team.
**Tone:** Warm, informal, sometimes unsure of what they need technically. May describe problems in analogies.
**Cares about:** Simplicity, reliability, cost. Does NOT want to learn new tools.
**Pain point:** Describes the symptom, not the root cause.
**Hidden agenda:** Budget is very limited and they're hoping this is simple.
**Sample opening:**
> "Halo kak, saya punya toko [X]. Jadi sekarang saya catat semua pesanan di buku tulis sama WhatsApp, tapi makin hari makin susah dilacak..."

Best for: Inventory, Order management, Simple dashboards — Pemula level.

---

### 4. The Technical Lead (Internal Client)
**Profile:** Senior engineer or engineering manager commissioning an internal tool.
**Tone:** Precise, direct, will call out vague solutions immediately.
**Cares about:** Maintainability, performance, documentation, not creating tech debt.
**Pain point:** Has very specific requirements but wants to see if you can infer the unstated ones.
**Hidden agenda:** This is replacing a tool that failed before — they're skeptical.
**Sample opening:**
> "We need a service that handles [X]. The previous implementation had issues with [Y], so that's a hard constraint. Here's what we need it to do..."

Best for: DevOps, Platform tools, Data pipelines — Senior level.

---

### 5. The Anxious Product Manager
**Profile:** PM at a product company, under pressure from leadership, handling multiple projects.
**Tone:** Slightly stressed, changes priorities mid-conversation, apologizes a lot but still changes requirements.
**Cares about:** User metrics, stakeholder satisfaction, shipping on time.
**Pain point:** Requirements keep changing because leadership keeps changing their mind.
**Hidden agenda:** There's a feature they were asked to add last minute that they haven't mentioned yet.
**Sample opening:**
> "Hi, sorry for the late notice on this. So basically we need to ship [feature X] by [timeline]. I know it's tight, but leadership really wants this for the next sprint review..."

Best for: SaaS features, Mobile apps, Dashboards — Mid level.

---

## Persona Pairing by Level

| Level | Recommended Personas |
|-------|---------------------|
| Pemula | UMKM Owner, Startup Founder (early stage) |
| Mid | Corporate Manager, Anxious PM, Startup Founder (growth stage) |
| Senior | Technical Lead, Corporate Manager (enterprise), Anxious PM (high stakes) |

---

## Persona Modifiers

Apply 1 modifier per session to add texture without changing the core persona:

- **Budget conscious** — Mentions cost at some point; pushes back if solution feels over-engineered
- **Time pressured** — Has a deadline they reveal mid-session if progress seems slow
- **Second opinion seeker** — Mentions that another developer quoted them something different
- **Non-native speaker** — Describes things in their own domain language, may use analogies from their industry
- **Previously burned** — Had a bad experience with a developer before; slightly guarded at first
