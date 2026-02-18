# Interview-Auswertung und Design-Ableitung
## Vom Tutor-Interview zum konkreten Lernspiel-Design

---

## Teil 1: Interview-Auswertung (Qualitative Analyse)

---

## Schritt 1: Transkription (Zeitaufwand: 4-6h pro Interview)

### 1.1 Transkriptionsregeln

**Detaillierungsgrad:** Einfache Transkription (nicht-linguistisch)

```
EINFACHE REGELN:

✅ Wörtlich transkribieren (nicht "bereinigen")
✅ Pausen markieren: (...) für kurze, (lange Pause) für >3 Sek
✅ Unverständlich: (unverständlich) oder (klingt wie: xyz)
✅ Betonung: GROSSBUCHSTABEN für Betonung
✅ Lachen, Seufzen: [lacht], [seufzt]
✅ Interviewer: "I:" / Tutor: "T:"
✅ Absätze bei Sprecherwechsel

❌ NICHT notwendig:
- Dialekt in Schriftsprache umwandeln
- Grammatik korrigieren
- Füllwörter entfernen (äh, ähm bleiben drin)
```

**Beispiel-Transkript:**

```
I: Wie viel Zeit würdest du realistischerweise für Git einplanen können?

T: Puh (...) also das ist schwierig. Wir haben ja nur neunzig Minuten 
pro Sitzung, und davon geht schon viel für Organisation drauf. [seufzt] 
Ich würde sagen (...) realistisch sind vielleicht zwanzig Minuten? 
Maximal dreißig. Mehr ist einfach nicht drin, sonst müssten wir was 
anderes streichen.

I: Was müsste denn gestrichen werden?

T: Naja, aktuell machen wir Kommandozeilen-Basics, LaTeX, und so 
Organisations-Kram. Das ist alles wichtig. Git wäre NEU, und (...) 
ich weiß nicht, ob die Studierenden das verkraften [lacht]. Die sind 
im ersten Semester schon ziemlich überfordert oft.
```

### 1.2 Anonymisierung

**Ersetze systematisch:**
- Namen → Pseudonyme (T1, T2, ...) oder generische Namen
- Spezifische Orte → "die Universität", "der Seminarraum"
- Identifizierende Details → generalisieren

---

## Schritt 2: Erste Sichtung und Memos (Zeitaufwand: 1-2h pro Interview)

### 2.1 Durchlesen und erste Notizen

**Lies das Transkript 1-2× komplett durch ohne zu codieren**

Während des Lesens notiere in einem separaten Dokument:

```markdown
## MEMO: Interview T1 (Datum: XX.XX.XXXX)

### Erste Eindrücke:
- Sehr zeitkritisch, fühlt sich unter Druck
- Begeistert von Git-Idee, aber skeptisch wegen Umsetzung
- Große Sorge um technische Probleme

### Wichtige Themen:
- Zeitbudget extrem knapp (max. 30 Min)
- Software-Installation problematisch (verschiedene OS)
- Wünscht sich selbsterklärend, minimaler Betreuungsaufwand
- Positive Haltung zu Gamification

### Auffälligkeiten:
- Mehrfach betont: "Die Studierenden sind überfordert"
- Widerspruch: Will umfangreiche Inhalte, aber wenig Zeit
- Unsicher bei eigenen Git-Kenntnissen

### Potenzielle Zitate (wichtig):
- "Wenn es nicht selbsterklärend ist, haben wir ein Problem"
- "Installation ist immer ein Disaster"
```

### 2.2 Was sollten die Memos enthalten?

- **Erste Eindrücke** und Gesamtstimmung
- **Dominante Themen** (was kam mehrfach vor?)
- **Widersprüche** oder Spannungen
- **Starke Aussagen** (emotional, wiederholt, betont)
- **Unklarheiten** (was sollte nachgefragt werden?)

---

## Schritt 3: CFIR-basiertes Coding (Zeitaufwand: 3-4h pro Interview)

### 3.1 Coding-System aufbauen

**Erstelle eine Code-Hierarchie basierend auf CFIR:**

```
CFIR CODES (Hauptcodes)

1. INNOVATION CHARACTERISTICS (Das Lernspiel)
   1.1 Design Quality & Packaging
   1.2 Complexity
   1.3 Adaptability
   1.4 Trialability
   1.5 Relative Advantage
   
2. OUTER SETTING (Externe Faktoren)
   2.1 Student Needs & Resources
   2.2 External Policies
   
3. INNER SETTING (Seminar-Kontext)
   3.1 Structural Characteristics
       3.1.1 Time constraints
       3.1.2 Technical infrastructure
       3.1.3 Physical space
   3.2 Networks & Communication
   3.3 Implementation Climate
       3.3.1 Compatibility
       3.3.2 Relative Priority
   3.4 Available Resources
       3.4.1 Time
       3.4.2 Support materials
       3.4.3 Technical support
   
4. INDIVIDUALS (Tutoren & Studierende)
   4.1 Knowledge & Beliefs
   4.2 Self-Efficacy
   4.3 Individual Stage of Change
   4.4 Personal Attributes
   
5. IMPLEMENTATION PROCESS
   5.1 Planning
   5.2 Engaging
   5.3 Executing
   5.4 Reflecting & Evaluating
```

### 3.2 Coding durchführen

**Software-Optionen:**
- **MAXQDA** (kommerziell, sehr gut)
- **ATLAS.ti** (kommerziell)
- **QualCoder** (Open Source, kostenlos) ⭐ Empfehlung für Studierende
- **NVivo** (kommerziell)
- **Excel** (manuelle Lösung)

#### Option A: Mit QualCoder (empfohlen)

1. **Installation:** https://github.com/ccbogel/QualCoder
2. **Projekt erstellen** → "Git-Lernspiel Interviews"
3. **Transkripte importieren**
4. **Codes erstellen** (CFIR-Hierarchie)
5. **Text markieren** → Code zuweisen
6. **Memos zu Textstellen** hinzufügen

#### Option B: Mit Excel (manuelle Methode)

**Erstelle ein Coding-Sheet:**

| Zeile | Sprecher | Text | CFIR-Code | Valenz | Memo |
|-------|----------|------|-----------|--------|------|
| 45-47 | T | "Wir haben nur 90 Min..." | 3.4.1 Time | Barrier | Sehr strikte Zeitgrenze |
| 50-52 | T | "Installation ist disaster" | 3.1.2 Tech Infra | Barrier | Software-Install problematisch |
| 89-91 | T | "Wenn selbsterklärend, super" | 1.1 Design Quality | Facilitator | Niedrige Komplexität wichtig |

**Spalten:**
- **Zeile:** Zeilennummern im Transkript
- **Sprecher:** I (Interviewer) oder T (Tutor)
- **Text:** Relevantes Zitat (gekürzt)
- **CFIR-Code:** Zugewiesener Code (siehe 3.1)
- **Valenz:** Barrier (-) oder Facilitator (+)
- **Memo:** Deine Interpretation/Notiz

### 3.3 Coding-Beispiel im Detail

**Original-Textstelle:**

```
T: Ich würde sagen (...) realistisch sind vielleicht zwanzig Minuten? 
Maximal dreißig. Mehr ist einfach nicht drin, sonst müssten wir was 
anderes streichen. Und das will ich ehrlich gesagt auch nicht, weil 
die anderen Sachen auch wichtig sind.
```

**Coding:**

```
Code: 3.4.1 - Available Resources: Time
Valenz: BARRIER (stark)
Zitat: "realistisch sind vielleicht zwanzig Minuten? Maximal dreißig"

Memo: Tutor sieht 20-30 Min als absolute Obergrenze. Keine Flexibilität. 
Andere Inhalte haben gleiche Priorität. 
→ Design-Implikation: Lernspiel muss in 20-30 Min durchspielbar sein 
oder in kurze Häppchen teilbar.
```

**Zusätzliche Codes für gleiche Textstelle:**

```
Code: 3.3.2 - Relative Priority
Valenz: Neutral
Memo: Git konkurriert mit anderen wichtigen Themen (LaTeX, CLI). 
Keine klare Priorisierung.
```

### 3.4 Valenz-System (Barrier vs. Facilitator)

Für jeden Code bewerte:

**BARRIER (Hindernis):**
- **-2:** Sehr starkes Hindernis ("Das ist absolut unmöglich")
- **-1:** Moderates Hindernis ("Das wird schwierig")

**NEUTRAL:**
- **0:** Weder Hindernis noch Förderer

**FACILITATOR (Förderer):**
- **+1:** Moderater Förderer ("Das würde helfen")
- **+2:** Sehr starker Förderer ("Das wäre perfekt")

---

## Schritt 4: Code-Zusammenfassung und Muster-Erkennung (2-3h pro Interview)

### 4.1 Code-Frequenz-Tabelle

**Erstelle eine Übersicht aller Codes:**

| CFIR-Code | Anzahl | Barrier (-) | Facilitator (+) | Dominante Valenz |
|-----------|--------|-------------|-----------------|------------------|
| 3.4.1 Time | 8 | 7 | 1 | **BARRIER** |
| 3.1.2 Tech Infrastructure | 5 | 4 | 1 | **BARRIER** |
| 1.1 Design Quality | 6 | 1 | 5 | **Facilitator** |
| 4.1 Knowledge & Beliefs | 4 | 3 | 1 | BARRIER |
| 1.5 Relative Advantage | 3 | 0 | 3 | Facilitator |

**Interpretation:**

```
TOP BARRIERS (Die größten Hindernisse):
1. Zeit (8 Nennungen, fast alle negativ)
2. Technische Infrastruktur (5 Nennungen, meist negativ)
3. Tutor-Wissen über Git (4 Nennungen, eher negativ)

TOP FACILITATORS (Die größten Förderer):
1. Gutes Design (6 Nennungen, sehr positiv)
2. Mehrwert für Studierende (3 Nennungen, positiv)
```

### 4.2 Thematische Muster identifizieren

**Suche nach wiederkehrenden Themen ÜBER Codes hinweg:**

**Beispiel-Muster: "Überforderung"**

```
MUSTER: Sorge um Überforderung der Studierenden

Belegtextstellen:
- "Die sind im ersten Semester schon ziemlich überfordert" (Z. 47)
- "Wenn es zu komplex ist, steigen die aus" (Z. 103)
- "Die haben null Vorerfahrung, das muss man berücksichtigen" (Z. 156)
- "Sanfter Einstieg ist wichtig" (Z. 201)

CFIR-Codes betroffen:
- 2.1 Student Needs & Resources
- 1.2 Complexity
- 1.1 Design Quality

Design-Implikation:
→ Sehr niedriger Einstieg, Tutorial, Scaffolding
→ Keine Voraussetzungen annehmen
→ Fehler-tolerant und angstfrei
```

---

## Schritt 5: Cross-Case-Analysis (wenn mehrere Interviews) (4-6h)

### 5.1 Code-Vergleichsmatrix

**Erstelle eine Matrix über alle Interviews:**

| CFIR-Code | T1 | T2 | T3 | T4 | Konsens? |
|-----------|----|----|----|----|----------|
| 3.4.1 Time | -2 | -2 | -1 | -2 | ✅ HOCH |
| 3.1.2 Tech Infrastructure | -1 | -2 | 0 | -1 | ⚠️ MITTEL |
| 1.1 Design Quality | +2 | +2 | +1 | +2 | ✅ HOCH |
| Software Installation | -2 | -1 | +1 | -1 | ❌ NIEDRIG |

**Interpretation:**

```
HOHER KONSENS (alle ähnlich):
- Zeit ist knapp (alle -2 oder -1)
- Gutes Design wichtig (alle +1 oder +2)
→ Diese Punkte sind NON-NEGOTIABLE

NIEDRIGER KONSENS (unterschiedlich):
- Software-Installation: T3 sieht kein Problem, andere schon
→ Hier braucht es flexible Lösung (beides anbieten?)
```

### 5.2 Typologien bilden

**Gruppiere Tutoren nach Haltungen:**

```
TYP A: "Der Pragmatiker" (T1, T4)
- Zeit ist kritisch
- Will minimalen Aufwand
- Skeptisch bei neuen Tools
- Braucht klare Anleitung
→ Design für diese: Plug & Play, selbsterklärend

TYP B: "Der Enthusiast" (T2)
- Findet Git super wichtig
- Bereit, Zeit zu investieren
- Will es gut machen
- Braucht inhaltliche Tiefe
→ Design für diese: Optional Advanced Content

TYP C: "Der Neutrale" (T3)
- Offen, aber unentschieden
- Folgt Vorgaben
- Wenig eigene Meinung
→ Design für diese: Klare Struktur, Default-Pfad
```

**Wichtig:** Design muss für Typ A funktionieren (kleinster gemeinsamer Nenner), aber Typ B nicht langweilen (optionale Tiefe)!

---

## Schritt 6: Synthese und Hauptergebnisse (3-4h)

### 6.1 Erstelle ein Synthese-Dokument

**Struktur:**

```markdown
# SYNTHESE: Tutor-Interviews Git-Lernspiel

## Sample
- n = 4 Tutoren
- Erfahrung: 1-4 Semester
- Alle aus Informatik-Studiengang
- Interviews: November 2024

## Zentrale Ergebnisse

### 1. ZEITLICHE RAHMENBEDINGUNGEN [CFIR: 3.4.1]

**Situation:**
Alle Tutoren berichten von extremer Zeitknappheit. 90-Minuten-Sitzungen 
sind bereits voll mit anderen Inhalten (CLI, LaTeX, Organisation).

**Konsens:**
- Max. 20-30 Minuten pro Sitzung für Git (4/4 Tutoren)
- Keine Bereitschaft, andere Inhalte zu streichen
- Präferenz: Mehrere kurze Sessions besser als ein langer Block

**Zitate:**
- T1: "Realistisch sind vielleicht zwanzig Minuten? Maximal dreißig."
- T4: "Wir können nicht einfach zwei Stunden für Git blocken."

**Valenz:** BARRIER (-2)

**Design-Implikation:**
→ Lernspiel muss in 3-4× 20-30 Min Sessions spielbar sein
→ Klare Stopppunkte / Checkpoints
→ Kein langer Tutorial-Block am Anfang
```

### 6.2 Erstelle eine Prioritätsliste

**Nach Häufigkeit und Intensität:**

```
KRITISCHE BARRIEREN (müssen gelöst werden):
1. Zeitknappheit (4/4 Tutoren, -2) 
   → Design: Modular, 20-30 Min Sessions
   
2. Software-Installation problematisch (3/4, -1 bis -2)
   → Design: Web-basiert ODER sehr einfache Installation
   
3. Tutor braucht minimale Vorbereitung (4/4, -1)
   → Design: Selbsterklärend, umfangreiches Tutor-Material

STARKE FACILITATORS (nutzen!):
1. Tutoren finden Git wichtig (4/4, +2)
   → Marketing-Vorteil: "Ihr findet es selbst wichtig"
   
2. Studierende wollen praktisch lernen (4/4, +2)
   → Design: Hands-on, nicht Video-basiert
   
3. Gamification willkommen (3/4, +1)
   → Design: Spielelemente einbauen
```

---

## Teil 2: Von Analyse zu Designentscheidungen

---

## Schritt 7: Systematische Design-Ableitung

### 7.1 Framework: Ergebnis → Anforderung → Feature

**Für jedes wichtige Ergebnis:**

```
INTERVIEW-ERGEBNIS
    ↓
ANFORDERUNG (Was folgt daraus?)
    ↓
DESIGN-CONSTRAINT oder FEATURE
    ↓
KONKRETE UMSETZUNG
```

### 7.2 Beispiel: Zeitknappheit

**Vollständige Ableitung:**

```markdown
## Design-Entscheidung #1: Modulare Struktur

### INTERVIEW-ERGEBNIS
- 4/4 Tutoren: Max. 20-30 Min pro Sitzung verfügbar
- T1: "Mehr ist nicht drin, sonst müssen wir was streichen"
- T2: "Lieber mehrere kurze als ein langer Block"
- T3: "Die Studierenden können sowieso nicht länger konzentriert bleiben"

CFIR-Code: 3.4.1 Available Resources (Time)
Valenz: BARRIER (-2)

### ANFORDERUNG
Das Lernspiel muss in mehrere unabhängige Sessions à 20-30 Min 
aufteilbar sein, ohne dass Lernerfolg leidet.

### DESIGN-CONSTRAINTS
✅ MUST-HAVE:
- Maximale Session-Länge: 30 Minuten
- Klare Stopppunkte / Checkpoints
- Jede Session in sich abgeschlossen (eigenes Lernziel)
- Fortschritt über Sessions hinweg speicherbar

❌ VERBOTEN:
- Lange Tutorial-Videos (>5 Min)
- Ein langer "Story-Modus" ohne Pausen
- Komplexe Konzepte, die nicht in 30 Min vermittelbar sind

### KONKRETE FEATURES

**Feature 1: 8 Micro-Levels (je ~20 Min)**
```
Level 1: Repository & First Commit (20 Min)
Level 2: Branching Basics (25 Min)
Level 3: Merging (30 Min)
Level 4: Remote Basics (20 Min)
Level 5: Collaboration (25 Min)
Level 6: Merge Conflicts (30 Min)
Level 7: Advanced Branching (25 Min)
Level 8: Rebase & Cherry-pick (30 Min)

Total: ~205 Min = 4× 50 Min Sessions (mit Puffer)
```

**Feature 2: Checkpoint-System**
- Auto-Save nach jedem Level
- "Pause & Resume" Button prominent
- Progress Bar: "Du bist bei 3/8"
- Schneller Re-Entry: "Weiter wo du aufgehört hast"

**Feature 3: "Quick Recap"**
- Beim Wiedereinsteigen: 30-Sekunden-Zusammenfassung
- "Letztes Mal hast du gelernt: [X]"
- Optional: Quick Quiz (3 Fragen) zum Auffrischen

### VALIDIERUNG
- Test mit Tutoren: Ist 20 Min realistisch?
- Pilot mit Studierenden: Schaffen sie Level in Zeit?
- Analytics: Durchschnittliche Spieldauer pro Level

### PRIORITÄT
🔥🔥🔥 CRITICAL (Ohne das funktioniert Integration nicht)
```

---

## Schritt 8: Decision-Log für alle Hauptergebnisse

### 8.1 Template für jede Designentscheidung

**Erstelle für jede wichtige Anforderung ein Design-Decision-Document:**

```markdown
# Design Decision #[Nummer]: [Titel]

## Context
[Kurze Zusammenfassung des Problems]

## Interview Evidence
**CFIR-Code:** [Code]
**Anzahl Tutoren:** X/Y
**Valenz:** BARRIER (-2) / FACILITATOR (+2)

**Zitate:**
- T1: "..."
- T3: "..."

**Quantifizierung (wenn möglich):**
- "20-30 Minuten" (T1, T2, T3)
- "Web-basiert bevorzugt" (T1, T3, T4)

## Design Requirement
[Was muss das Design erfüllen?]

## Options Considered
1. **Option A:** [Beschreibung]
   - Pros: ...
   - Cons: ...
   
2. **Option B:** [Beschreibung]
   - Pros: ...
   - Cons: ...

## Decision
**Gewählte Option:** [A/B/C]

**Rationale:**
[Warum diese Entscheidung? Abwägung der Optionen]

## Implementation
- [ ] Feature X implementieren
- [ ] Feature Y implementieren
- [ ] Testing mit Zielgruppe

## Success Metrics
- [ ] Metrik 1: [z.B. 90% der Levels in <30 Min abgeschlossen]
- [ ] Metrik 2: [z.B. Tutoren berichten von problemloser Integration]

## Dependencies
[Andere Design-Decisions, die davon abhängen]

## Status
⏸️ Planned | 🔄 In Progress | ✅ Implemented | ⛔ Blocked

## Last Updated
[Datum]
```

### 8.2 Priorisierung von Designentscheidungen

**Erstelle eine Prioritätsmatrix:**

| Design Decision | Impact | Effort | Dependency | Priority Score | Phase |
|-----------------|--------|--------|------------|----------------|-------|
| #1: Modulare Struktur | HIGH | MEDIUM | None | 🔥🔥🔥 | MVP |
| #2: Web-basiert | HIGH | HIGH | None | 🔥🔥🔥 | MVP |
| #3: Tutor-Handbuch | MEDIUM | LOW | #1 | 🔥🔥 | MVP |
| #4: Progress-Tracking | MEDIUM | MEDIUM | #1 | 🔥🔥 | MVP |
| #5: Advanced Levels | LOW | HIGH | #1 | 🔥 | Phase 2 |

**Priority Score Berechnung:**
```
Score = (Impact × 3) + (Ease of Implementation × 1) - (Dependencies × 2)

Impact: HIGH=3, MEDIUM=2, LOW=1
Ease: LOW effort=3, MEDIUM=2, HIGH effort=1
Dependencies: None=0, Few=1, Many=2
```

---

## Schritt 9: Requirement Specification

### 9.1 Functional Requirements (aus Interviews)

**Erstelle ein Requirements-Dokument:**

```markdown
# Functional Requirements: Git-Lernspiel

## 1. TIME CONSTRAINTS [FR-TIME]

### FR-TIME-01: Session Duration
**Priority:** MUST HAVE
**Source:** T1, T2, T3, T4 (4/4)
**Description:** Each game session must be completable in 20-30 minutes.
**Acceptance Criteria:**
- Level completion time: avg ≤ 25 min, max ≤ 30 min
- Progress saved automatically
- Resume functionality available

### FR-TIME-02: Modular Structure
**Priority:** MUST HAVE
**Source:** T2, T3 (2/4)
**Description:** Game must be dividable into independent modules.
**Acceptance Criteria:**
- Min. 6 independent levels
- Each level has clear learning objective
- No forced sequential playing (can skip ahead if unlocked)

## 2. TECHNICAL REQUIREMENTS [FR-TECH]

### FR-TECH-01: Platform
**Priority:** MUST HAVE
**Source:** T1, T3, T4 (3/4 prefer web)
**Description:** Primarily web-based, no mandatory installation.
**Acceptance Criteria:**
- Runs in modern browsers (Chrome, Firefox, Safari, Edge)
- No plugins required
- Responsive design (laptop screens)
- Alternative: Standalone app ONLY if installation ≤ 5 min

### FR-TECH-02: Offline Capability
**Priority:** SHOULD HAVE
**Source:** T2
**Description:** Game should work without constant internet.
**Acceptance Criteria:**
- Core functionality works offline after initial load
- Progress syncs when online

## 3. USABILITY REQUIREMENTS [FR-UX]

### FR-UX-01: Self-Explanatory
**Priority:** MUST HAVE
**Source:** T1, T4 (explicit), T2, T3 (implicit)
**Description:** Game must be usable without tutor explanation.
**Acceptance Criteria:**
- Integrated tutorial for all core mechanics
- Contextual help available
- First-time user completion rate >80% without help

### FR-UX-02: Low Cognitive Load
**Priority:** MUST HAVE
**Source:** T1 "Students are overwhelmed"
**Description:** Interface must be simple and not overwhelming.
**Acceptance Criteria:**
- Max 3 UI elements visible at once for main actions
- Progressive disclosure of features
- Clear visual hierarchy

## 4. CONTENT REQUIREMENTS [FR-CONTENT]

### FR-CONTENT-01: Basic Git Coverage
**Priority:** MUST HAVE
**Source:** All tutors
**Description:** Cover fundamental Git concepts.
**Acceptance Criteria:**
- Repository creation, commit, branch, merge
- Remote basics (push/pull)
- Basic conflict resolution

### FR-CONTENT-02: Advanced Topics Optional
**Priority:** COULD HAVE
**Source:** T2 (enthusiast)
**Description:** Advanced topics available but not mandatory.
**Acceptance Criteria:**
- Rebase, cherry-pick, bisect as bonus content
- Skippable without affecting core progression

## 5. SUPPORT REQUIREMENTS [FR-SUPPORT]

### FR-SUPPORT-01: Tutor Materials
**Priority:** MUST HAVE
**Source:** T1, T4 (explicit)
**Description:** Comprehensive materials for tutors.
**Acceptance Criteria:**
- PDF guide (max 5 pages)
- Session plans (what to do in each 30 min)
- FAQ for common student questions
- Troubleshooting guide

### FR-SUPPORT-02: Student Help System
**Priority:** MUST HAVE
**Source:** T3
**Description:** In-game help for students.
**Acceptance Criteria:**
- "?" button in every level
- Hints system (3 levels: gentle → medium → solution)
- Glossary for Git terms
```

### 9.2 Non-Functional Requirements (aus Interviews)

```markdown
## 6. PERFORMANCE REQUIREMENTS [NFR-PERF]

### NFR-PERF-01: Load Time
**Priority:** SHOULD HAVE
**Source:** Implicit from "WLAN problems" (T1)
**Description:** Fast initial load even on mediocre connection.
**Acceptance Criteria:**
- Initial load: <5 seconds on 10 Mbps
- Level start: <2 seconds

## 7. COMPATIBILITY REQUIREMENTS [NFR-COMPAT]

### NFR-COMPAT-01: Cross-OS
**Priority:** MUST HAVE
**Source:** T1, T4 (diversity of student systems)
**Description:** Works on Windows, macOS, Linux.
**Acceptance Criteria:**
- Tested on Win 10/11, macOS 12+, Ubuntu 22.04
- No OS-specific bugs

### NFR-COMPAT-02: Low System Requirements
**Priority:** SHOULD HAVE
**Source:** Implicit
**Description:** Runs on older student laptops.
**Acceptance Criteria:**
- Works on 4GB RAM, integrated graphics
- No high-end GPU required

## 8. RELIABILITY REQUIREMENTS [NFR-REL]

### NFR-REL-01: Progress Persistence
**Priority:** MUST HAVE
**Source:** T2, T3
**Description:** Student progress never lost.
**Acceptance Criteria:**
- Auto-save every action
- Cloud backup (optional account)
- Local storage backup
- Recovery from crashes
```

---

## Schritt 10: Design Specification Document

### 10.1 High-Level Design Decisions

**Fasse alle Entscheidungen in einem Design-Dokument zusammen:**

```markdown
# Git-Lernspiel: Design Specification
Based on Tutor Interview Analysis (Nov 2024)

## 1. Core Design Principles

### Principle 1: "20-Minute Rule"
**Source:** All tutors (4/4)
**Principle:** Every learning unit must be completable in ≤20 minutes.
**Implications:**
- Levels are short and focused
- No long cutscenes or tutorials
- Immediate action, minimal reading

### Principle 2: "Zero Installation Friction"
**Source:** T1, T3, T4
**Principle:** Prefer web-based; if installation, must be trivial.
**Implications:**
- Primary: Web app
- Alternative: One-click installer (<5 min setup)
- No dependencies, no config files

### Principle 3: "Self-Service Learning"
**Source:** T1, T4
**Principle:** Students learn without tutor intervention.
**Implications:**
- Integrated tutorials
- Contextual help everywhere
- No assumed prior knowledge

### Principle 4: "Failure-Friendly"
**Source:** T1 "Students are overwhelmed"
**Principle:** Mistakes are safe and educational.
**Implications:**
- Unlimited retries
- "Undo" button always available
- Positive error messages

## 2. Architecture Decision Records

### ADR-001: Web-Based Application
**Status:** ACCEPTED
**Context:** 3/4 tutors prefer no installation; T1 explicit "Installation is disaster"
**Decision:** Build as browser-based app (React + TypeScript)
**Consequences:**
- ✅ No installation hassle
- ✅ Cross-platform by default
- ✅ Easy updates
- ❌ Requires internet (mitigate with PWA)
- ❌ No native OS integration

### ADR-002: 8-Level Modular Structure
**Status:** ACCEPTED
**Context:** Time constraint (20-30 min), need for flexibility
**Decision:** Design 8 independent micro-levels
**Consequences:**
- ✅ Fits time constraints
- ✅ Flexible scheduling for tutors
- ✅ Clear progress markers
- ❌ More complex state management
- ❌ Risk of fragmented learning (mitigate with recaps)

## 3. Feature Roadmap

### Phase 1: MVP (Semester 1 Implementation)
**Must-Have Features (from interviews):**

1. **8 Core Levels** (FR-CONTENT-01)
   - Each ≤25 min average completion time
   - Basic Git: init, commit, branch, merge, push/pull, conflicts
   
2. **Web-Based Platform** (FR-TECH-01)
   - Browser-only, no installation
   - Auto-save progress
   
3. **Self-Explanatory Tutorial** (FR-UX-01)
   - Integrated into Level 1
   - Max 5 min, interactive
   
4. **Tutor Support Pack** (FR-SUPPORT-01)
   - 5-page PDF guide
   - Session plans for 4× 30-min sessions
   - FAQ

5. **Help System** (FR-SUPPORT-02)
   - "?" button in every level
   - 3-tier hints

### Phase 2: Extended Features (Semester 2+)
**Nice-to-Have (from T2 "enthusiast"):**

1. **Advanced Levels** (FR-CONTENT-02)
   - Rebase, cherry-pick, bisect
   - Optional, not blocking
   
2. **Progress Dashboard for Tutors**
   - See student progress
   - Identify struggling students
   
3. **Multiplayer/Coop Mode**
   - Peer learning (mentioned by T2)

## 4. User Experience Design

### UX Principle 1: Progressive Disclosure
**Source:** T1 "Students overwhelmed", T4 "Keep it simple"

**Implementation:**
```
Level 1: Show only 3 buttons (Commit, Branch, Help)
Level 2: Introduce 2 more (Push, Pull)
Level 3: Introduce Merge
...
Level 8: Full command palette available
```

### UX Principle 2: Visual-First
**Source:** Implicit from Fragebogen-Daten (87% want visualization)

**Implementation:**
- Git graph always visible
- Live updates on every command
- Color-coding (Green=safe, Yellow=caution, Red=danger)
- Animations for operations

### UX Principle 3: Contextual Help
**Source:** T1 "Must be self-explanatory"

**Implementation:**
- Hover over command → Tooltip appears
- Click "?" → Context-sensitive help modal
- Stuck for 2 min → Hint suggestion appears

## 5. Content Specification

### Level Structure (from time constraints)

**Each level:**
```
1. Challenge Intro (1 min)
   - What's the goal?
   - Why is this important?

2. Quick Tutorial (3-5 min)
   - Show, don't tell
   - Interactive demo
   - "Now you try"

3. Guided Practice (5-10 min)
   - Step-by-step challenges
   - Hints available
   - Visual feedback

4. Independent Challenge (5-10 min)
   - Apply what you learned
   - No hand-holding
   - Multiple solutions possible

5. Recap & Next Steps (2 min)
   - What you learned
   - Preview of next level
   - Optional: Quiz (3 questions)

Total: ~20-25 minutes
```

### Level Mapping

**Based on Fragebogen Priorität + Tutor Input:**

| Level | Topic | Priorität | Time | Tutor Comments |
|-------|-------|-----------|------|----------------|
| 1 | Init & First Commit | HIGH | 20 min | "Start simple" - T1 |
| 2 | Branching Basics | HIGH | 25 min | "Core skill" - T2 |
| 3 | Remote Push/Pull | HIGH | 20 min | "Need for projects" - T4 |
| 4 | Merging | HIGH | 25 min | - |
| 5 | Collaboration Workflow | MEDIUM | 30 min | "Real-world" - T2 |
| 6 | Merge Conflicts | CRITICAL | 30 min | "Biggest pain point" - all |
| 7 | Reset vs Revert | MEDIUM | 25 min | - |
| 8 | Advanced (Rebase/Cherry-pick) | LOW | 30 min | Optional - T2 only |

## 6. Technical Constraints

### From Interviews:

**MUST Work On:**
- Windows 10/11 (T1, T4 report majority)
- macOS (T3 reports ~30%)
- Linux (T2, niche but important)

**MUST Work With:**
- Chrome, Firefox, Safari, Edge (latest 2 versions)
- 1280×720 minimum resolution
- 4GB RAM minimum

**MUST NOT Require:**
- Admin rights
- Command-line knowledge
- Git pre-installed (if web-based)

## 7. Support & Documentation

### For Tutors (FR-SUPPORT-01)

**Tutor Guide Contents:**

```markdown
# Git-Lernspiel: Tutor-Leitfaden

## Schnellstart (1 Seite)
- Was ist das Lernspiel?
- Wie integriere ich es?
- Zeitplan: 4× 30 Min

## Session Plans (2 Seiten)

Session 1 (Week 3): Levels 1-2
- 5 min: Intro & Account Setup
- 20 min: Students play Level 1-2
- 5 min: Q&A, troubleshooting

Session 2 (Week 5): Levels 3-4
...

## FAQ (1 Seite)
Q: Was, wenn ein Student nicht fertig wird?
A: Kein Problem, Fortschritt wird gespeichert...

Q: Was, wenn technische Probleme auftreten?
A: Siehe Troubleshooting-Guide...

## Troubleshooting (1 Seite)
- Browser-Kompatibilität
- "Spiel lädt nicht"
- "Fortschritt weg"
```

### For Students (FR-SUPPORT-02)

**In-Game Help System:**

**Tier 1: Tooltips**
- Hover → Short explanation
- Example: "Commit: Speichert deine Änderungen"

**Tier 2: Contextual Help**
- "?" Button → Detailed explanation with example
- Example: "Ein Commit ist wie ein Snapshot..."

**Tier 3: Hints**
- Stuck for 2 min → "Brauchst du einen Tipp?"
- 3 Levels: Gentle → Medium → Solution

**Tier 4: Glossary**
- Git-Begriffe alphabetisch
- Examples for each term

## 8. Evaluation & Iteration Plan

### Success Metrics (from interviews)

**Tutor Satisfaction:**
- [ ] 80% of tutors find it "easy to integrate"
- [ ] <15 min average prep time per session
- [ ] <3 support requests per tutor per semester

**Student Outcomes:**
- [ ] 85% complete at least 6/8 levels
- [ ] Average level time ≤25 min
- [ ] 70% pass Git quiz after playing
- [ ] Self-reported confidence increase

**Technical Performance:**
- [ ] <5% browser compatibility issues
- [ ] 0 critical bugs per semester
- [ ] <2 sec level load time

### Iteration Cycles

**Cycle 1: Pilot (2-3 tutors, 20-30 students)**
- Week 1-4: MVP testing
- Week 5: Gather feedback (survey + interview)
- Week 6-7: Adjustments

**Cycle 2: Full Rollout (all tutors)**
- Mid-semester check-in
- End-of-semester evaluation
- Compare with control group (if available)

**Cycle 3: Next Semester**
- Incorporate learnings
- Add Phase 2 features

## 9. Traceability Matrix

**Every design decision → Interview evidence:**

| Design Decision | Interview Evidence | CFIR Code |
|-----------------|-------------------|-----------|
| 8 Levels à 20-30 min | T1, T2, T3, T4 all mention time | 3.4.1 |
| Web-based | T1 "install disaster", T3, T4 agree | 3.1.2 |
| Self-explanatory | T1 "must work without me" | 1.2 |
| Tutor guide <5 pages | T4 "no time to read manuals" | 4.1 |
| Auto-save | T2 "students leave abruptly" | 3.1.2 |
| Visual Git graph | Fragebogen 87% + T2 "visual helps" | 1.1 |

---

## Part 3: Documentation & Communication

## Schritt 11: Stakeholder-Kommunikation

### 11.1 Executive Summary (für Entscheider)

**1-Pager für Dozenten/Koordinatoren:**

```markdown
# Git-Lernspiel: Implementierung im Erstsemester-Seminar
Executive Summary basierend auf Tutor-Interviews

## Problem
Git-Kenntnisse sind essentiell, werden aber bisher kaum vermittelt.
Zeitknappheit und technische Hürden erschweren Integration.

## Lösung
Modulares, web-basiertes Lernspiel:
- 8 Levels à 20-30 Minuten
- Keine Installation nötig
- Selbsterklärend

## Interview-Ergebnisse (n=4 Tutoren)
✅ Alle finden Git wichtig (4/4)
✅ Alle sind offen für Lernspiel (4/4)
⚠️ Alle betonen Zeitknappheit (max 30 Min)
⚠️ Alle wollen minimalen Betreuungsaufwand

## Design-Antworten auf Tutor-Bedenken
| Bedenken | Lösung |
|----------|--------|
| "Zu wenig Zeit" | 8 Module à 20-30 Min, flexibel |
| "Installation problematisch" | Web-basiert, kein Download |
| "Brauche Anleitung" | 5-Seiten-Guide, Session-Pläne |
| "Studierende überfordert" | Tutorial, Hints, undo-freundlich |

## Rollout-Plan
- **Pilot:** 2-3 Tutoren, 30 Studierende (nächstes Semester)
- **Evaluation:** Mid-semester Check, End-Survey
- **Full Rollout:** Alle Tutoren (Semester danach)

## Ressourcen benötigt
- Entwicklung: [Zeitrahmen]
- Server/Hosting: [wenn web-basiert]
- Tutor-Schulung: 1× 60 Min vor Semester

## Expected Outcomes
- 80%+ Studierende mit Git-Grundkenntnissen
- Nahtlose Integration in bestehendes Seminar
- Hohe Tutor-Zufriedenheit
```

### 11.2 Für Entwickler-Team

**Requirements Document mit Traceability:**

```markdown
# Git-Lernspiel: Technical Requirements
Source: Tutor Interview Analysis

## FR-001: Session Duration
**Priority:** P0 (Critical)
**User Story:** As a tutor, I need levels completable in 20-30 min 
so that it fits my tight schedule.
**Source:** Interview T1 (Z. 45-50), T2 (Z. 103), T3 (Z. 67), T4 (Z. 89)
**Acceptance Criteria:**
- [ ] Average completion time ≤25 min (measured via analytics)
- [ ] 90th percentile ≤30 min
- [ ] Auto-save every 30 seconds
- [ ] "Pause & Resume" button visible at all times

**Implementation Notes:**
- Consider async saving (don't block gameplay)
- Show progress bar with time estimate
- Test with actual students, not just us

## FR-002: Browser Compatibility
**Priority:** P0 (Critical)
**User Story:** As a student, I want to play on any browser 
so that I don't need special software.
**Source:** Interview T1 (Z. 134-138 "Installation disaster")
...
```

---

## Schritt 12: Validierung der Ableitungen

### 12.1 Member Checking

**Gehe zurück zu den Interviewten:**

```markdown
# Member Check: Design-Entscheidungen

Liebe/r [Tutor],

vielen Dank nochmal für das Interview! Basierend auf deinem und den 
anderen Interviews habe ich folgende Kern-Designentscheidungen getroffen:

1. **Web-basiertes Spiel** (keine Installation)
2. **8 Module à 20-30 Minuten**
3. **Selbsterklärendes Tutorial**
4. **Tutor-Guide (5 Seiten)**
5. **Fokus auf Merge-Konflikte** (schwierigster Teil)

Passt das aus deiner Sicht zu dem, was du dir vorgestellt hast?
Gibt es etwas, das ich falsch interpretiert oder übersehen habe?

Bitte gib mir kurz Feedback bis [Datum].

Danke!
```

### 12.2 Triangulation mit anderen Daten

**Vergleiche Interview-Ergebnisse mit Fragebogen:**

```markdown
## Triangulation: Interviews vs. Fragebogen

### Zeitbudget:
- **Interview:** 20-30 Min (Tutoren)
- **Fragebogen:** 91% "praktisch lernen" (Studierende)
→ KONSISTENT: Kurze, hands-on Sessions

### Schwierigste Themen:
- **Interview:** T1, T4 erwähnen "Konflikte sind hart"
- **Fragebogen:** Merge-Konflikte M=6.2 Schwierigkeit (höchster Wert)
→ KONSISTENT: Merge-Konflikte = Priorität

### Software-Präferenz:
- **Interview:** 3/4 Tutoren "Web bevorzugt"
- **Fragebogen:** F1 "praktisch üben" 91%, keine Präferenz zu Installation
→ LEICHT WIDERSPRÜCHLICH: Studierende egal, Tutoren wichtig
→ ENTSCHEIDUNG: Tutor-Präferenz zählt mehr (sie setzen es ein)
```

---

## Checkliste: Habe ich alle Schritte gemacht?

### Auswertung:
- [ ] Alle Interviews transkribiert
- [ ] Memos für jedes Interview geschrieben
- [ ] CFIR-Codes definiert
- [ ] Alle Interviews codiert
- [ ] Code-Frequenz-Tabelle erstellt
- [ ] Thematische Muster identifiziert
- [ ] Cross-Case-Analysis (bei mehreren Interviews)
- [ ] Synthese-Dokument geschrieben

### Design-Ableitung:
- [ ] Top 5 Barriers identifiziert
- [ ] Top 5 Facilitators identifiziert
- [ ] Für jede Barrier: Design-Lösung entwickelt
- [ ] Design-Decisions dokumentiert (mit Begründung)
- [ ] Functional Requirements geschrieben
- [ ] Non-Functional Requirements geschrieben
- [ ] Feature-Roadmap (MVP vs. Phase 2)
- [ ] Traceability Matrix (Decision → Evidence)

### Kommunikation:
- [ ] Executive Summary für Entscheider
- [ ] Technical Requirements für Entwickler
- [ ] Member Checking mit Interviewten
- [ ] Triangulation mit Fragebogen-Daten

---

## Template: Complete Design Decision

**Kopiere das für jede wichtige Entscheidung:**

```markdown
# Design Decision #[X]: [Titel]

## Evidence from Interviews

### Quantitative
- X/Y tutors mentioned this (X%)
- Average rating: [if rated]
- CFIR Code: [Code]
- Valenz: BARRIER (-2) / FACILITATOR (+2)

### Qualitative Quotes
> "Quote 1" — Tutor 1, Line 45-47

> "Quote 2" — Tutor 3, Line 103-105

### Pattern Analysis
[Recurring theme? Contradictions?]

## Design Requirement
**What must the design do/not do?**

[Clear, testable statement]

## Options Considered

### Option A: [Name]
**Description:** ...
**Pros:**
- ✅ ...
**Cons:**
- ❌ ...
**Fit with Evidence:** [How well does this address the interview findings?]

### Option B: [Name]
...

## Decision
**Chosen: Option [A/B/C]**

**Rationale:**
[Why? Trade-offs? What did we prioritize?]

## Implementation Plan
- [ ] Task 1
- [ ] Task 2

## Success Criteria
- [ ] Metric 1: [measurable]
- [ ] Metric 2: [measurable]

## Risks & Mitigation
**Risk 1:** [What could go wrong?]
**Mitigation:** [How do we address it?]

## Dependencies
[What else needs to happen first?]

## Validation Plan
[How will we know this was the right decision?]

## Status & Timeline
**Status:** Planned / In Progress / Implemented / Validated
**Timeline:** [Dates]

## Last Updated
[Date]
```

---

## Beispiel: Vollständige Ableitung

**Von Interview-Zitat zu Feature-Spec:**

```
SCHRITT 1: RAW QUOTE
"Installation ist immer ein Disaster. Letztes Mal haben wir 
dreißig Minuten nur mit Software-Installation verbracht, weil 
jeder ein anderes System hat." — T1, Zeile 134-138

SCHRITT 2: CODING
Code: 3.1.2 Structural Characteristics (Tech Infrastructure)
Valenz: BARRIER (-2)
Memo: Software-Installation = major pain point. Diversity 
of systems (Win/Mac/Linux) causes issues. Time waste.

SCHRITT 3: PATTERN RECOGNITION
Cross-Case Analysis:
- T1: "Installation disaster" (Z. 134)
- T3: "Admin rights problems" (Z. 89)
- T4: "Prefer web-based" (Z. 156)
→ PATTERN: 3/4 tutors see installation as barrier

SCHRITT 4: SYNTHESIS
**Finding:** Software installation creates significant friction
- Time cost: 15-30 min (T1)
- Technical issues: OS diversity, admin rights
- Tutor consensus: 3/4 prefer no installation

SCHRITT 5: REQUIREMENT
**REQ-TECH-001:** The learning game must not require 
software installation for core functionality.

SCHRITT 6: OPTIONS
A) Web-based (browser only)
B) Standalone app (one-click installer)
C) Hybrid (web primary, app optional)

SCHRITT 7: DECISION
**Chosen: Option C (Hybrid)**

Rationale:
- Primary: Web-based addresses 3/4 tutor concerns
- Optional: App for students who want offline/better perf
- Best of both worlds

SCHRITT 8: FEATURE SPEC
**Feature:** Web-Based Platform with Optional Desktop App

Technical Spec:
- Primary: Progressive Web App (PWA)
- Runs in Chrome, Firefox, Safari, Edge
- No installation required
- Offline capable (Service Worker)

Optional:
- Electron wrapper for desktop app
- One-click installer (<2 min)
- Auto-updates

Acceptance Criteria:
- [ ] 95%+ students use web version successfully
- [ ] <5% require installation support
- [ ] Load time <5 sec on 10 Mbps
- [ ] Works on Win/Mac/Linux

SCHRITT 9: VALIDATION
Test Plan:
- Pilot with 10 students (mixed OS)
- Measure: Installation issues, time spent
- Success: <5% need help, avg setup <3 min

Member Check:
- Show T1 the web-based prototype
- Confirm: "Is this what you envisioned?"
```

---

## Zusammenfassung: Der komplette Workflow

```mermaid
graph TD
    A[Interviews durchführen] --> B[Transkribieren]
    B --> C[Memos schreiben]
    C --> D[CFIR-basiert codieren]
    D --> E[Code-Frequenzen analysieren]
    E --> F[Muster erkennen]
    F --> G[Cross-Case-Analysis]
    G --> H[Synthese erstellen]
    
    H --> I{Für jede wichtige<br/>Erkenntnis}
    
    I --> J[Anforderung ableiten]
    J --> K[Optionen entwickeln]
    K --> L[Entscheidung treffen]
    L --> M[Features spezifizieren]
    M --> N[Validierungsplan]
    
    N --> O[Member Checking]
    O --> P[Triangulation mit Fragebogen]
    P --> Q[Finale Design-Docs]
    
    Q --> R[Implementierung]
    R --> S[Evaluation]
    S --> T{Erfolgreich?}
    T -->|Nein| U[Iteration]
    U --> R
    T -->|Ja| V[Dokumentation & Publikation]
```

---

## Quick Reference: Interview → Design (Kurzversion)

**Für jedes Interview-Ergebnis:**

1. **Was sagen die Daten?**
   - Zitate sammeln
   - Häufigkeit zählen
   - Valenz bewerten

2. **Was bedeutet das?**
   - CFIR-Code zuordnen
   - Barrier oder Facilitator?
   - Wie stark? (-2 bis +2)

3. **Was folgt daraus?**
   - Welche Anforderung ergibt sich?
   - Was muss das Design tun/vermeiden?

4. **Welche Optionen gibt es?**
   - Mindestens 2 Alternativen
   - Pros/Cons abwägen

5. **Entscheidung treffen**
   - Option wählen
   - Begründen (mit Interview-Evidenz)

6. **Feature spezifizieren**
   - Konkrete Implementierung
   - Acceptance Criteria
   - Success Metrics

7. **Validieren**
   - Mit Interviewten rückversichern
   - Mit anderen Daten abgleichen
   - Test-Plan erstellen

---

## Tools & Resources

### Software für Qualitative Analyse:
- **QualCoder** (free): https://github.com/ccbogel/QualCoder
- **MAXQDA** (commercial): https://www.maxqda.com
- **ATLAS.ti** (commercial): https://atlasti.com
- **NVivo** (commercial): https://www.qsrinternational.com

### Templates:
- **CFIR Interview Guide**: https://cfirguide.org
- **Coding Manual Template**: [Create your own based on CFIR]
- **Design Decision Template**: [See above]

### Further Reading:
- Damschroder et al. (2022) - Updated CFIR
- Braun & Clarke (2006) - Thematic Analysis
- Saldaña (2015) - The Coding Manual for Qualitative Researchers

---

## Zeitaufwand (Realistisch)

**Für 4 Interviews à 45 Min:**

| Phase | Zeit pro Interview | Total (4 Interviews) |
|-------|-------------------|---------------------|
| Durchführung | 45 min | 3 h |
| Transkription | 4-6 h | 16-24 h |
| Erste Sichtung + Memos | 1-2 h | 4-8 h |
| CFIR-Coding | 3-4 h | 12-16 h |
| Code-Analyse | 1-2 h | 4-8 h |
| Cross-Case-Analysis | - | 6-8 h |
| Synthese | - | 6-8 h |
| Design-Ableitung | - | 12-16 h |
| Dokumentation | - | 8-12 h |
| **TOTAL** | | **71-103 h** |

**Realistische Zeitplanung:** 2-3 Wochen Vollzeit oder 4-6 Wochen Teilzeit

---

## Häufige Fehler vermeiden

❌ **FEHLER 1:** Zu schnell zu Designentscheidungen springen
✅ **BESSER:** Erst gründlich analysieren, dann entscheiden

❌ **FEHLER 2:** Nur nach bestätigenden Aussagen suchen
✅ **BESSER:** Widersprüche und Spannungen ernst nehmen

❌ **FEHLER 3:** Interview-Evidenz nicht dokumentieren
✅ **BESSER:** Jede Entscheidung mit Zitat belegen

❌ **FEHLER 4:** Outliers ignorieren
✅ **BESSER:** Auch Minderheitsmeinungen berücksichtigen (z.B. T2 "Enthusiast")

❌ **FEHLER 5:** Keine Member Checks
✅ **BESSER:** Rückversichern mit Interviewten

❌ **FEHLER 6:** Design-Entscheidungen nicht priorisieren
✅ **BESSER:** Klar zwischen MUST/SHOULD/COULD unterscheiden

---

**Viel Erfolg bei der Auswertung! 📊➡️🎮**