# 🍽️ Hladový dav / Hungry Crowd

**Claude skill, který najde, za co jsou lidi v digitálu ochotni platit — a nechá to posoudit 8 slavnými podnikatelskými hlavami.**
*A Claude skill that finds what people actually pay for online — and runs it past 8 famous founder minds.*

[🇨🇿 Česky](#-česky) · [🇬🇧 English](#-english)

---

## 🇨🇿 Česky

### Proč
Většina nápadů umře, protože začínají nápadem, ne poptávkou. Hladový dav jde opačně: nejdřív najde lidi, kteří problém cítí a už za něco platí — teprve potom řeší, co jim prodat.

### Co dělá
1. **Sbírá signály** z českých a slovenských zdrojů — Bazoš, FB skupiny, Heureka, Firmy.cz, poptávkové portály, Google Trends.
2. **Seskupí je do příležitostí** („kdo má jaký problém, jak ho dnes řeší a co ho štve").
3. **Oboduje je 0–25** podle 5 kritérií: bolest, už platí, dosah, opakování, důkaz trhu.
4. **Panel 8 hlav** — Hormozi, Paul Graham, Pieter Levels, Rob Walling, Peter Thiel, Jeff Bezos, Steve Jobs, Naval — dá verdikt, skóre a výtku.
5. **Navrhne test do 7 dní** s konkrétní cenou v Kč a prahem úspěchu.
6. **Vydá report** — top 3 příležitosti, citace z praxe, skóre, verdikt panelu.

### Instalace
**Claude Code**
```bash
git clone https://github.com/Petetong0/hladovy-dav.git
cp -r hladovy-dav/skills/hladovy-dav ~/.claude/skills/
```
**Claude.ai / aplikace** — stáhni [`hladovy-dav.zip`](download/hladovy-dav.zip) a nahraj v *Nastavení → Capabilities → Skills*.

### Použití
> „Najdi mi, za co jsou ochotni platit řemeslníci na Moravě."
> „Hladový dav: malé obce a jejich komunikace s občany."
> „Najdi mi něco, co se dá prodávat jako digitální produkt do 1 000 Kč."

---

## 🇬🇧 English

### Why
Most ideas die because they start with an idea instead of demand. Hungry Crowd flips it: first find people who feel the pain and already pay for something — then figure out what to sell them.

### What it does
1. **Collects signals** — Reddit, G2/Capterra, app stores, Upwork, Google Trends.
2. **Groups them into opportunities** ("who has what problem, how they solve it today, what they hate").
3. **Scores them 0–25** on 5 criteria: pain, already pays, reach, recurrence, market proof.
4. **Panel of 8 minds** — Hormozi, Paul Graham, Pieter Levels, Rob Walling, Peter Thiel, Jeff Bezos, Steve Jobs, Naval — gives a verdict, score and objection.
5. **Designs a 7-day test** with a concrete price and success threshold.
6. **Writes a report** — top 3 opportunities, real-world evidence, scores, panel verdict.

### Install
**Claude Code**
```bash
git clone https://github.com/Petetong0/hladovy-dav.git
cp -r hladovy-dav/skills/hungry-crowd ~/.claude/skills/
```
**Claude.ai / apps** — download [`hungry-crowd.zip`](download/hungry-crowd.zip) and upload it in *Settings → Capabilities → Skills*.

### Usage
> "Find what dentists in the UK will pay for."
> "Hungry Crowd: Shopify stores under $1M revenue."
> "Find me something I can sell as a digital product under $50."

---

## Struktura / Structure
```
skills/
├── hladovy-dav/        # 🇨🇿 CZ/SK trh
│   ├── SKILL.md
│   ├── references/     # zdroje-cz, skore, panel-8-hlav
│   └── templates/      # report.md
└── hungry-crowd/       # 🇬🇧 global
    ├── SKILL.md
    ├── references/     # sources, scoring, panel-8-minds
    └── templates/      # report.md
```

## Poznámka k panelu / About the panel
Hlavy hodnotí podle svých veřejně známých principů — skill nevymýšlí citáty a nejde o žádnou spolupráci ani doporučení od těchto osob.
*The minds judge by their publicly known principles — the skill never invents quotes, and none of these people are affiliated with or endorse this project.*

## Autor / Author
**Petr Kvapil** — Mohelnice, CZ. Chceš rešerši trhu na míru? Ozvi se. / *Want custom market research done for you? Get in touch.*

Licence: MIT
