<h1 align="center">Olá, eu sou o Douglas Scarello 👋</h1>
<p align="center">Engenheiro de Software | Python · Backend · IA Local</p>

**💻 Linguagens**
<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
</p>

**🚀 Frameworks**
<p align="left">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
</p>

**🗄️ Infraestrutura e Dados**
<p align="left">
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/NetworkX-blue?style=for-the-badge" alt="NetworkX"/>
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest"/>
</p>

**🤖 Especialidades**
<p align="left">
  <img src="https://img.shields.io/badge/IA_Local-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="IA Local"/>
  <img src="https://img.shields.io/badge/Criptografia-black?style=for-the-badge" alt="Criptografia"/>
  <img src="https://img.shields.io/badge/Grafos_e_Algoritmos-orange?style=for-the-badge" alt="Grafos e Algoritmos"/>
</p>

---

### 👨‍💻 Sobre Mim

Engenheiro de Software com foco em **Python e backend**. Gosto de problema que tem resposta verificável: algoritmo que você mede, pipeline que você roda de novo e dá o mesmo número, teste que falha quando devia falhar.

Documento o que funciona **e o que não funciona** — se um módulo não foi validado em condição real, está escrito no README que não foi. Usuário de **Arch (Manjaro)**, entusiasta de Open Source.

* 🐍 **Backend:** APIs REST com FastAPI e Express, camadas separadas (`routes → services → repositories`), migrações SQL versionadas com runner próprio, autenticação com bcrypt + JWT em cookie `httpOnly`.
* 🤖 **IA Local:** Pipelines 100% offline, sem API paga — Silero VAD, faster-whisper, Ollama, Piper.
* 🔐 **Criptografia:** Rust com as crates Dalek (X25519, Ed25519), ChaCha20-Poly1305, onion routing e mix-networks.
* 📐 **Algoritmos:** Dijkstra e K-caminhos mínimos (Yen) sobre grafos de dezenas de milhares de arestas, com benchmark reproduzível.
* 📍 **Localização:** Florianópolis, SC — Brasil.

---

### 🗂️ Projetos Públicos

| Projeto | O que é | Estado verificável |
|---|---|---|
| **[gov-analise](https://github.com/DouglasScarello/gov-analise)** | Plataforma de dados públicos brasileiros: coleta, limpa e cruza **11 fontes oficiais** (Câmara, Senado, TSE, Bacen, SICONFI, IBGE, CNJ DataJud, PNCP, Portal da Transparência) num warehouse DuckDB, servido por API FastAPI e consumido por frontend Next.js. | 9.755 linhas, 172 arquivos — o maior do portfólio. **Sem suíte de testes automatizados**, e o pipeline precisa de uma coleta longa antes de rodar: `data/` é gitignored porque um dos arquivos passa de 200 MB. |
| **[voz-civica](https://github.com/DouglasScarello/voz-civica)** | Assistente de voz de mão dupla, 100% local: escuta, transcreve, responde com LLM local e fala. Silero VAD + faster-whisper + Ollama + Piper. | **18/18 testes passando.** README traz tabela *Implementado × Validado* marcando o que ainda não foi testado com microfone real. |
| **[AeroGraph](https://github.com/DouglasScarello/AeroGraph)** | Motor de navegação aérea global: 3.224 aeroportos e 36.826 rotas num `DiGraph` em memória, menor caminho via Dijkstra e alternativas via Yen. | **13/13 testes passando.** `benchmark.py` reproduz os números do README (~9 ms Dijkstra, ~66 ms Yen K=3). Pesos tarifários são sintetizados — declarado no README. |
| **[BlackChannel](https://github.com/DouglasScarello/BlackChannel)** | Protocolo experimental de onion routing em Rust: identidade de chave dupla, mix-network assíncrona em Tokio, padding adaptativo. | **7/7 testes passando** (`cargo test`). PoC acadêmica, sem auditoria externa. |
| **[gerenciador-projetos](https://github.com/DouglasScarello/gerenciador-projetos)** | Kanban com autenticação: Node.js + Express + PostgreSQL e cliente React. | **9/9 testes passando.** bcrypt, rate-limit no login, cookie `httpOnly`+`sameSite=strict`, migration runner versionado. |

---

### 💼 Experiência de Destaque

* **ForgeBot (2025):** Desenvolvimento de bots e sistemas de automação escaláveis usando FastAPI e Django.
* **Website Central (2023 - 2024):** Implementação de soluções Web3 e conexões de pagamentos descentralizados com Vue.js e PostgreSQL.
* **CryptoFuse.net (2023):** Arquitetura integral de uma plataforma de exchange de criptomoedas, do banco de dados ao deploy.
* **Fábrica de Balões (2019 - 2023):** Gestão técnica de integrações de API de ERP (Bling) e automação de fluxos logísticos.

---

### 🗣️ Idiomas

* 🇧🇷 **Português:** Nativo
* 🇺🇸 **Inglês:** Intermediário (Leitura e Escrita Técnica Avançada)
* 🇪🇸 **Espanhol:** Intermediário (Conversação)

---

### 🌐 Vamos nos conectar?

<div align="center">
  <a href="https://www.linkedin.com/in/douglas-remor-395774278/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:dog.douglas10009@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</div>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=DouglasScarello&show_icons=true&theme=radical&hide_border=true&count_private=true" alt="Estatísticas do GitHub"/>
</p>
