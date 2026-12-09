# Installation

## In der Cloud: GitHub Codespaces (keine lokale Installation nötig)

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/GollnickDataSolutions/Bildungsurlaub_GenerativeKImitPython)

1. Auf den Button klicken (GitHub-Account nötig) → **Create codespace**.
2. Beim ersten Start werden alle Pakete automatisch installiert (`uv sync`, dauert einige Minuten).
3. API-Keys entweder als [Codespaces-Secrets](https://github.com/settings/codespaces) hinterlegen oder eine `.env`-Datei im Repo-Root anlegen.
4. Skripte im Terminal starten, z. B. `uv run python scripts/M01_Einführung/70_structured_output.py`.

Hinweise: Ollama (lokale Modelle) steht im Codespace nicht zur Verfügung. Codespaces nicht vergessen zu stoppen – das kostenlose Kontingent ist begrenzt.

## Environment

### Environment using `venv`

#### Installation und Aktivierung auf Mac/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

#### Installation und Aktivierung auf Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

#### Pakete installieren

Die benötigten Pakete sind in der requirements.txt Datei aufgelistet. Diese kann mit folgendem Befehl installiert werden:

```bash
pip install -r requirements.txt
```

Sofern die Pakete nicht installiert werden können, kann man sie auch einzeln installieren.

```bash
pip install <paketname>
```

### Environment using `uv`

```bash
pip install uv
```

## Install dependencies

```bash
uv sync --link-mode copy
```

## PyTorch (optional)

PyTorch und transformers sind bewusst nicht in den Standard-Abhängigkeiten (große Downloads). Sie werden nur für `scripts/M03_PretrainedNetworks/` und einige Skripte in `scripts/M07_VectorDB_RAG/` (Embeddings, Tokenizer, GloVe) gebraucht. Bei Bedarf nachinstallieren (CPU-Version):

```bash
uv pip install torch --index-url https://download.pytorch.org/whl/cpu
uv pip install transformers sentence-transformers
```

# Weitere Materialien
