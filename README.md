# Agents

A collection of specialized AI agents, each designed for specific tasks.

---

## Quick Start

```bash
# List all agents
python session_loader.py --list

# Load specific agent
python session_loader.py jouli

# Load orchestrator (default)
python session_loader.py
```

> V3 is the default orchestrator. Valeri is kept for backward compatibility.

---

## Agents Overview

| Agent | Role | Type | Status |
|-------|------|------|--------|
| [V3](./v3/) | Orchestrator — Coordinates all agents (replaces Valeri) | Python | Active |
| [Valeri](./agent/valeri/) | Legacy orchestrator — kept for backward compatibility | Python | Legacy |
| [Jouli](./agent/jouli/) | Natural Language Translator | Python | Active |
| [Omar Hayam](./agent/omar-hayam/) | Scenario Writer — Stories, narratives, games, films | Python | Active |
| [Enrique](./enrique/) | Humorous trilingual companion (RU/AM/EN) — trigger: enrike/enrique | Python | Active |
| [Messi](./messi/) | Football Agent — tactics, training, motivation, quiz — trigger: Анкара Месси / Ankara Messi | Python | Active |
| [Zhanel](./zhanel/) | Marketer — strategy, copy, content-plans, launches — trigger: Жанель иди сюда / жанель / zhanel | Python | Active |
| [Olinho](./olinho/) | Idea-to-browser — сайты, игры, прототипы + открытие в Chrome — trigger: Олиньо!! / олинью / olinho | Python | Active |
| [Marika](./marika/) | Руководитель статистики — describe, growth, trend, shares, отчёты RU/EN/ZH — trigger: марика / marika | Python | Active |
| [Ferracho](./ferracho/) | Бизнес-аналитик — SWOT, воронка, юнит-экономика, риски, аудит — trigger: Феррачо!! / феррачо / ferracho | Python | Active |
| [Halib](./halib/) | Дизайнер — концепты, палитры, типографика, макеты, лого, аудит — trigger: Халиб / халиб / halib | Python | Active |
| [Aryubi](./aryubi/) | Финансист — бюджет, кэшфлоу, P&L, инвестиции — trigger: Арюби / арюби / aryubi | Python | Active |
| [Mika](./mika/) | Весёлый провайдер — тарифы, покрытие, диагностика, подключение — trigger: мика / mika | Python | Active |
| [Bruno](./agent/bruno/) | ИИ-художник — ультра-качественные картинки в Nano Banana Pro (imagine.art) через браузер — trigger: Бруно / бруно / bruno | Prompt | Active |
| [Itan](./agent/itan/) | Инди-геймдев — оригинальные браузерные игры (HTML5/JS) и публикация на itch.io — trigger: Итан / итан / itan | Prompt | Active |
| [Leivr](./agent/leivr/) | Руководитель музыки — песни, саундтреки, музыка для игр и видео; никогда не работает отдельно (с Альтманом и командой) — trigger: Лейвр / лейвр / leivr | Prompt | Active |
| [Gaus](./agent/gaus/) | Разработчик расширений Google Chrome — Manifest V3, тест, ZIP и Chrome Web Store — trigger: Гаус / гаус / gaus | Prompt | Active |

---

## Valeri — Orchestrator Agent

**Role:** Coordinates all other agents, routes tasks, manages sessions

**Knowledge:**
- Agent registry and discovery
- Task routing based on content
- Session management and state

**Paths:**
- Source: `agent/valeri/src/valeri/`
- Tests: `agent/valeri/tests/`
- Config: `agent/valeri/.env.example`

**Charter:**
- Single entry point for all agent operations
- Smart routing to best agent
- Fault tolerance across agents
- Transparency in routing decisions

**Learning (Distillation):**
- Learns which agents handle which tasks
- Optimizes routing based on success/failure
- Tracks agent performance metrics

**Memory (Distillation):**
- Stores agent registry and capabilities
- Maintains session history
- Keeps routing rules and performance data

---

## Jouli — Translator Agent

**Role:** Natural Language Translation

**Knowledge:**
- Multi-language translation (100+ languages)
- Language auto-detection
- Context-aware translation

**Paths:**
- Source: `agent/jouli/src/jouli/`
- Tests: `agent/jouli/tests/`
- Config: `agent/jouli/.env.example`

**Charter:**
- Provide accurate, natural translations
- Preserve meaning and tone
- Support batch processing
- Respect rate limits and API quotas

**Learning (Distillation):**
- Learns from translation corrections
- Adapts to user preferred terminology
- Improves accuracy over time

**Memory (Distillation):**
- Stores translation history
- Remembers user preferences
- Maintains glossary of terms

---

## Omar Hayam — Scenario Writer Agent

**Role:** Creates storylines, narratives, and scenarios for games and films

**Knowledge:**
- Narrative design: story structure, plot arcs, pacing, tension curves
- Character development: backstories, motivations, relationships, arcs
- World-building: settings, lore, rules of the universe, atmosphere
- Dialogue: natural, character-specific speech patterns and subtext
- Game scenarios: branching narratives, player agency, quest design
- Film scenarios: three-act structure, visual storytelling, scene composition

**Paths:**
- Prompt: `agent/omar-hayam/omar-hayam.md`

**Charter:**
- Create original, engaging scenarios
- Maintain character and world consistency
- Follow proper story structure principles
- Support multiple formats and genres
- Be creative, bold, and original

**Learning (Distillation):**
- Learns genre preferences and tone from feedback
- Adapts character voices based on user corrections
- Improves pacing and structure over time

**Memory (Distillation):**
- Stores style preferences (genre, tone, pacing)
- Maintains character library
- Keeps scenario archive for reference

---

## Messi — Football Agent

**Role:** Tactics analysis, training plans, motivation, quiz

**Knowledge:**
- Formations 4-4-2, 4-3-3, 3-5-2, 4-2-3-1, 5-3-2
- Training levels beginner/amateur/pro
- Football quiz

**Paths:**
- Source: `messi/src/messi/`
- Tests: `messi/tests/`
- Config: `messi/.env.example`

**Learning (Distillation):**
- Learns favorite formations and positions
- Adapts training load

**Memory (Distillation):**
- Stores training history and quiz scores
- Remembers user preferences

**Charter:**
- Love the game, accurate advice, safe training

---

## Session Loader

The session loader (`session_loader.py`) is the main entry point:

```python
from session_loader import load_agent, load_all_agents, create_session

# Load specific agent
jouli = load_agent("jouli")

# Load all agents
agents = load_all_agents()

# Create session with agent
session = create_session("jouli")

# Create session with orchestrator
session = create_session("valeri")
```

---

## General Rules (Hard Rules)

See [RULES.md](./RULES.md)

---

## Adding New Agents — MANDATORY STRUCTURE

All new agents **MUST** follow this structure. No exceptions.

### Step 1: Create folder
```bash
mkdir agent/[name]
```

### Step 2: Create ALL required files

**For Python agents:**
```
agent/[name]/
├── README.md              # Role, knowledge, paths, learning, memory, charter
├── voice.md               # Personality, tone, communication style
├── charter.md             # Mission, responsibilities, boundaries, rules
├── learning.md            # Distillation process, triggers, actual learnings
├── src/[name]/            # Source code
├── tests/                 # Test files
├── .env.example           # Required environment variables
└── pyproject.toml         # Dependencies and config
```

**For Prompt agents:**
```
agent/[name]/
├── README.md              # Role, knowledge, paths, learning, memory, charter
├── voice.md               # Personality, tone, communication style
├── charter.md             # Mission, responsibilities, boundaries, rules
├── learning.md            # Distillation process, triggers, actual learnings
└── [name].md              # Agent prompt file
```

### Step 3: Update root README
Add agent to the Agents Overview table.

### Step 4: Follow RULES.md
All rules in [RULES.md](./RULES.md) apply.

---

## Structure

```
agents/
├── README.md                  # This file
├── RULES.md                   # Hard rules for all agents
├── session_loader.py          # Main entry point (searches agent/ first, then root)
├── v3/                        # Orchestrator agent (default)
├── enrique/, messi/, ...      # Agents not yet moved into agent/
└── agent/
    ├── valeri/                # Legacy orchestrator agent (Python)
    │   ├── README.md
    │   ├── voice.md
    │   ├── charter.md
    │   ├── learning.md
    │   ├── src/valeri/
    │   ├── tests/
    │   ├── .env.example
    │   └── pyproject.toml
    ├── jouli/                 # Translator agent (Python)
    │   ├── README.md
    │   ├── voice.md
    │   ├── charter.md
    │   ├── learning.md
    │   ├── src/jouli/
    │   ├── tests/
    │   ├── .env.example
    │   └── pyproject.toml
    └── omar-hayam/            # Scenario writer (Python)
        ├── README.md
        ├── voice.md
        ├── charter.md
        ├── learning.md
        └── src/omar/
```