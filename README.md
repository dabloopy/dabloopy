# 👋 Hi, I'm Brian Lopez
 
**CS Master's student (AI focus) @ University of San Francisco · USMC Veteran → Software Engineer**
📍 San Francisco Bay Area · 🎯 Seeking Summer 2027 Software Engineering internships
 
## 🚀 About Me
 
- 🔭 **Platform & DevOps intern at [PriceDepth](https://pricedepth.com)** (Jun 2026 – Sept 2026) — a real-time pricing platform for graded collectibles. Still contributing part-time on issues.
- 🌱 M.S. Computer Science (AI concentration), expected Spring 2028. B.S. Mechanical Engineering, SFSU.
- 🎖️ Sergeant, U.S. Marine Corps (2011–2018), then construction project engineering before switching to software.
 
## 🧩 Featured projects
 
**[PantryScan](https://github.com/dabloopy/PantryScan)** — an ingredient-aware recipe agent. Scan a barcode or type what's in your pantry, set your allergies and diet, and get recipes ranked by an LLM — with safety enforced in deterministic code *before and after* the model, so it can never suggest something you're allergic to.
 
- Java 21 · Spring Boot 3.5 · PostgreSQL + Flyway · Open Food Facts · Spoonacular · Anthropic Java SDK
- Sealed `Restriction` hierarchy, immutable domain model, hand-written SQL via `JdbcClient`
- 259 tests (`@WebMvcTest` slices, `@RestClientTest`, Testcontainers), GitHub Actions CI, fully offline demo mode
- Built with [@jwong59-1](https://github.com/jwong59-1) for CS601
 
**[GolfCaddy](https://github.com/dabloopy/golfcaddy)** — an offline mobile golf caddie that recommends a club from your carry *distribution*, not your average, by minimizing expected strokes.
- TypeScript (Expo / React Native) on device · Python ballistics ODE solver that emits a versioned model artifact
- Scoring logic implemented twice (TypeScript and Python), with CI checking both against one golden fixture to 1e-9
- **[PrecisionCaddie](https://github.com/dabloopy/golfcaddy/tree/main/research/bayesian-network)** (*research prototype*) a discrete Bayesian network, P(Club | Skill, Distance, Lie, Wind), with a 14×180 CPT derived from a Gaussian shot-outcome engine and exact inference via Variable Elimination (pgmpy)
 
## 🛠️ Tech Stack & Tools
 
| Category | Technologies |
|---|---|
| Languages | Java, Python, TypeScript/JavaScript, SQL |
| Backend | Spring Boot, Node.js, FastAPI, REST API design |
| Mobile | React Native (Expo), expo-sqlite + Drizzle |
| Data | PostgreSQL, Flyway, Supabase |
| AI / ML | Probabilistic ML (Bayesian networks, pgmpy), Anthropic SDK, LLM agents with code-enforced guardrails, prompt design |
| Testing & DevOps | JUnit 5, Testcontainers, pytest, Docker, GitHub Actions, Linux |
 
## 🌐 Connect with Me
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/brian-lopez-370ab0102)
 
