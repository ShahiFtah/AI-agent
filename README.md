# 🤖 AI-agent med AgentScope og Ollama

En **lokal AI-assistent** som kjører helt på din egen maskin. Den bruker rammeverket [AgentScope](https://github.com/agentscope-ai/agentscope) og språkmodellen **Llama 3** gjennom [Ollama](https://ollama.com/). Agenten snakker norsk og kan svare på spørsmål, søke på nettet og skrive Python-kode som den lagrer og eventuelt kjører for deg.

Siden modellen kjører lokalt, trenger du ingen API-nøkkel, og samtalene forlater ikke maskinen din. Det eneste unntaket er nettsøk.

---

## ✨ Funksjoner

| Funksjon | Beskrivelse |
|---|---|
| 💬 **Chat på norsk** | Svarer på norsk, eller på engelsk hvis du spør på engelsk. Husker samtalen mens programmet kjører. |
| 🌐 **Nettsøk** | Når agenten trenger fakta, svarer den med `SEARCH: <spørsmål>`. Programmet søker da via DuckDuckGo og gir resultatet tilbake til agenten, som lager et endelig svar. |
| 💻 **Kodegenerering** | Ser svaret ut som Python-kode, lagres det automatisk som `generated_code.py` på skrivebordet ditt. |
| ▶️ **Kjør koden (valgfritt)** | Du blir spurt om du vil kjøre koden, og må bekrefte to ganger før noe skjer. |
| 🚪 **Avslutt** | Skriv `exit`. |

---

## 🧠 Slik fungerer det

```
        Du skriver en melding
                 │
                 ▼
     ┌───────────────────────┐
     │  ReActAgent (Llama 3) │
     └───────────┬───────────┘
                 │ svar
     ┌───────────┼──────────────────────────┐
     ▼           ▼                          ▼
 Vanlig svar   «SEARCH: …»             Python-kode
     │           │                          │
  vises        DuckDuckGo-søk         lagres på skrivebordet
               → resultat tilbake     → «Vil du kjøre koden?»
               → endelig svar         → kjøres etter bekreftelse
```

Agenten bygger på **ReAct-mønsteret** (Reason + Act): modellen resonnerer om hva den skal gjøre, og programmet utfører handlingen og gir resultatet tilbake.

---

## 🚀 Kom i gang

### Krav

- Python 3.10 eller nyere
- [Ollama](https://ollama.com/download) installert og startet

### 1. Last ned modellen

```bash
ollama pull llama3
```

### 2. Klon og installer

```bash
git clone https://github.com/ShahiFtah/AI-agent.git
cd AI-agent
pip install -r requirements.txt
```

### 3. Start agenten

```bash
python agent.py
```

Du ser `🤖 AgentScope starter...`. Skriv en melding og trykk Enter.

### Eksempler

```
Hva er hovedstaden i Australia?
Søk opp siste nytt om fornybar energi i Norge
Skriv et Python-program som regner ut fakultet av et tall
```

---

## 🔒 Sikkerhet

Agenten kan kjøre kode som en språkmodell har skrevet. Det er gjort så trygt som et lite eksperiment tillater:

- Koden kjøres **aldri** uten at du først svarer `ja` og deretter trykker Enter.
- Koden kjøres med `exec()` i et begrenset miljø uten innebygde funksjoner (`__builtins__` er tomt). Det stopper mye, men er **ikke** en ekte sandkasse.
- **Les alltid koden før du kjører den.** Den ligger på skrivebordet ditt som `generated_code.py`.

---

## 🗂️ Struktur

```
AI-agent/
├── agent.py               # Hovedprogrammet: chat, nettsøk, lagring og kjøring av kode
├── requirements.txt       # agentscope, ollama, requests, beautifulsoup4
├── from agentscope.py     # Første eksperiment: enkel chat med llama3.2
└── from agentscope1.py    # Andre eksperiment: rensing av kode og websøk med BeautifulSoup
```

`agent.py` er den ferdige versjonen. De to `from agentscope*.py`-filene er tidligere utkast som er tatt vare på for å vise utviklingen.

---

## 🔧 Tilpasning

- **Bytt modell:** endre `model_name="llama3:latest"` i `agent.py` til en annen modell du har lastet ned med Ollama, for eksempel `llama3.2` eller `mistral`.
- **Endre personlighet:** rediger `sys_prompt` i `agent.py`.
- **Endre hvor koden lagres:** endre stien i variabelen `desktop`.

---

## 🛠️ Teknologi

| Teknologi | Brukes til |
|---|---|
| [AgentScope](https://github.com/agentscope-ai/agentscope) | Agentrammeverk (`ReActAgent`, `UserAgent`, minne) |
| [Ollama](https://ollama.com/) | Kjører Llama 3 lokalt |
| [DuckDuckGo Instant Answer API](https://duckduckgo.com/api) | Nettsøk uten API-nøkkel |
| [Requests](https://requests.readthedocs.io/) | HTTP-kall |

---

Laget av [Shahi Ftah](https://shahiftah.me).
