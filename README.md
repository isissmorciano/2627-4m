# 2627-4m — Architettura e Modellazione Software

Repository degli esercizi di **Ingegneria del Software e Programmazione a Oggetti** per la classe 4ª (Indirizzo Informatica e Telecomunicazioni).

Il percorso adotta la metodologia professionale **Design-First**: nei percorsi di implementazione il codice Python non è il punto di partenza, ma l'anello finale di una catena formale di analisi, modellazione e collaudo automatico. Il modulo `m04` si concentra invece sulla sola modellazione.

---

## 🧭 La Catena Metodologica a 5 Stadi

Nei percorsi di implementazione il problema viene affrontato attraverso 5 fasi sequenziali:

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│ 1. REQUISITI & SPECIFICHE (User Story & Criteri di Accettazione)            │
│    Formulazione "Come [Attore] voglio [Azione] per [Scopo]"                 │
│    + Checklist delle regole di business e vincoli di confine.               │
├─────────────────────────────────────────────────────────────────────────────┤
│ 2. MODELLAZIONE STATICA DEI DATI (ER vs UML in parallelo)                   │
│    - Tabella su disco (Diagramma ER con PK e Foreign Key)                   │
│    - Oggetto in memoria RAM (Class Diagram UML con visibilità e tipi)       │
├─────────────────────────────────────────────────────────────────────────────┤
│ 3. MODELLAZIONE DINAMICA (Diagramma di Sequenza)                            │
│       Regola Aurea: ogni freccia in ingresso genera un metodo operativo     │
│       e definisce il principio di delega tra oggetti.                       │
├─────────────────────────────────────────────────────────────────────────────┤
│ 4. SVILUPPO PYTHON MODERNO (@dataclass)                                     │
│    Implementazione pulita con Type Hints, field(default_factory=list),      │
│    super().__init__(), override polimorfici e serializzazione JSON.         │
├─────────────────────────────────────────────────────────────────────────────┤
│ 5. COLLAUDO AUTOMATICO (Pytest sui Criteri di Accettazione)                 │
│    Test deterministici a presidio di ogni singolo criterio e caso limite.   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🗂️ Articolazione dei Moduli (52 Esercizi)

Il corso è organizzato in 8 moduli:

| Modulo | Cartella | Argomenti Chiave | N° Esercizi |
| :--- | :--- | :--- | :--- |
| **`m00`** | `src/m00_requisiti_e_user_stories/` | Requisiti informali, User Stories, Criteri di Accettazione, Edge Cases, Scomposizione Epic, Detective dei Requisiti. | **6** |
| **`m01`** | `src/m01_prima_entita_e_dataclass/` | Prima entità: Primary Key (PK), classi tradizionali con `__init__`/`self`, passaggio a `@dataclass`, metodi di stato, invarianti di salute/saldo/magazzino. | **8** |
| **`m02`** | `src/m02_relazioni_1_1_e_1_n/` | Due entità: Foreign Key (UNIQUE per 1:1, lato Molti per 1:N), Diagrammi di Sequenza, `default_factory=list`, Principio di Delega, aggregazioni carrello/scuola. | **8** |
| **`m03`** | `src/m03_relazioni_nn_ed_ereditarieta/` | Relazioni N:N con Entità di Raccordo (doppia FK e dati propri), Ereditarietà IS-A con `super()`, Override e Polimorfismo a runtime. | **8** |
| **`m04`** | `src/m04_modellazione_er_uml/` | Esercizi di modellazione ER e UML a complessità crescente, senza implementazione. | **8** |
| **`m05`** | `src/m05_persistenza_dati_json/` | RAM vs Disco: serializzazione con `asdict()`, deserializzazione e ricostruzione grafi di oggetti vivi, campo discriminatore polimorfico, test round-trip con `tmp_path`. | **4** |
| **`m06`** | `src/m06_architettura_c4_model/` | Visione di Sistema pre-progetto: C4 Livello 1 (System Context: utenti e API esterne) e Livello 2 (Container: Frontend, Backend Python, Database, Storage). | **6** |
| **`m07`** | `src/m07_progetti_sintesi_design_first/` | Progetti di sintesi completi in sottocartelle dedicate: 1 estensione guidata (RPG) + 3 tracce di business (Centro Sportivo, Flotta Veicoli, Corsi Palestra). | **4** |

---

## 📄 Struttura di un Esercizio

All'interno di ciascun modulo, ogni esercizio ha una cartella `esXX/` con una struttura standard:

- `description.md`: Capitolato del committente, User Story, Criteri di Accettazione, istruzioni ed **Esempio di Esecuzione del `main()`**.
- `student.md`: File di design in cui lo studente redige i diagrammi Mermaid richiesti (`erDiagram`, `classDiagram`, `sequenceDiagram`).
- `student.py`: Scheletro Python da implementare con docstring, metodi e funzione `main()`.
- `reference.md`: Soluzione modello del docente per i diagrammi Mermaid.
- `reference.py`: Soluzione modello del docente per il codice Python.

Nei progetti finali (`m07`), ogni cartella di progetto racchiude l'intera suite: `description.md`, `design_student.md`, `modello_student.py`, `gestore_student.py` e i rispettivi file `_reference`.

Nei moduli `m02` e `m03` non è richiesta la realizzazione di diagrammi di sequenza; quelli eventualmente presenti sono forniti come esempi.

Nel modulo `m04`, dedicato esclusivamente alla modellazione, ogni esercizio contiene `description.md`, `student.md` e `reference.md`; non sono richiesti codice, diagrammi di sequenza o test. Gli esercizi crescono da 3 a 10 entità/classi.

---

## 🛠️ Installazione e Setup dell'Ambiente

Il progetto richiede **Python 3.10+** e **Pytest**.

### 1. Clonazione e creazione ambiente virtuale
```bash
git clone https://github.com/<tua-organizzazione>/2627-4m.git
cd 2627-4m

python -m venv .venv

# Su Linux / macOS / WSL:
source .venv/bin/activate

# Su Windows (PowerShell / Git Bash):
.venv\Scripts\activate
```

### 2. Installazione dipendenze di qualità
```bash
pip install pytest
```

---

## 🧪 Esecuzione dei Test di Collaudo

Esegui i comandi dalla radice del repository. I test verificano che le implementazioni soddisfino i Criteri di Accettazione formalizzati.
L'uso di `python -m pytest` rende importabile il pacchetto `src`; quando si eseguono più moduli insieme, `--import-mode=importlib` evita collisioni tra file di test con lo stesso nome.

### Test dello Studente (Cartelle `tests/test_mXX_*`)

* **Eseguire tutti i test di un intero modulo:**
  ```bash
  python -m pytest tests/test_m01_entita
  python -m pytest tests/test_m02_relazioni
  python -m pytest tests/test_m03_espansione
  python -m pytest tests/test_m05_persistenza
  python -m pytest tests/test_m07_progetti
  ```

* **Eseguire i test di un singolo esercizio:**
  ```bash
  python -m pytest tests/test_m01_entita/test_es01.py
  python -m pytest tests/test_m02_relazioni/test_es04.py
  python -m pytest tests/test_m07_progetti/test_p01.py
  ```

* **Eseguire tutti i test dello studente dell'intero anno:**
  ```bash
  python -m pytest --import-mode=importlib tests/test_m01_entita tests/test_m02_relazioni tests/test_m03_espansione tests/test_m05_persistenza tests/test_m07_progetti
  ```

Le implementazioni studente contengono parti da completare: i relativi test possono quindi fallire fino al completamento degli esercizi.

---

### Test delle Soluzioni Docente (Cartelle `*_reference`)

I test reference verificano le soluzioni complete del docente (`reference.py` e, nei progetti, i file `*_reference.py`):

* **Eseguire i test reference di un modulo:**
  ```bash
  python -m pytest tests/test_m01_entita_reference
  python -m pytest tests/test_m02_relazioni_reference
  python -m pytest tests/test_m03_espansione_reference
  python -m pytest tests/test_m05_persistenza_reference
  python -m pytest tests/test_m07_progetti_reference
  ```

* **Eseguire tutti i test reference dell'anno:**
  ```bash
  python -m pytest --import-mode=importlib tests/test_m01_entita_reference tests/test_m02_relazioni_reference tests/test_m03_espansione_reference tests/test_m05_persistenza_reference tests/test_m07_progetti_reference
  ```

Nella verifica del 1° dicembre 2026, tutti i 111 test reference sono passati.


---

## 🎯 Regola Aurea del Detective di 4ª Anno
> *"Un diagramma non è una decorazione grafica e un test non serve a verificare la sintassi. Ogni diagramma ER mappa il database su disco, ogni freccia di sequenza genera un metodo in RAM, e ogni test Pytest collauda che una regola di business del committente sia inviolabile."*