# CliniChronos

**A multilingual, offline desktop tool for creating clear, printable medication schedules.**

> Helping patients understand *what to take, when to take it, and for how long* — in a language they can read.

<!-- Replace the screenshot path below after capturing your application's main window. -->
<p align="center">
  <img src="docs/images/screenshots/01-main-window.png" alt="CliniChronos main application window" width="900" />
</p>

<p align="center">
  <strong>Python</strong> · <strong>PySide6 / Qt</strong> · <strong>Offline Desktop App</strong> · <strong>PDF & Print</strong>
</p>

---

## The problem CliniChronos is trying to solve

In many outpatient settings, patients leave a clinic with medicine instructions written on a tablet strip, medicine wrapper, or syrup-bottle cap. Short handwritten marks and dose patterns may be familiar to the person who wrote them, but they are not always easy for every patient or caregiver to interpret.

This can create two practical problems:

- **Instructions can be difficult to understand.** Patients with limited reading confidence, older adults, or caregivers may struggle to interpret shorthand or handwritten marks.
- **Doses can be forgotten.** People with busy routines may forget whether a medicine is due in the morning, afternoon, or evening.

A separate, easy-to-read medication schedule can make the instructions easier to follow. CliniChronos was created around that idea: turn the prescriber's medicine instructions into a structured document that can be reviewed, printed, and shared with the patient.

### The kind of handwritten markings that inspired the idea

The following images are **AI-generated illustrations**, not photographs of a real doctor, clinic, or patient. They are included only to visually explain the problem that motivated the project. Marks such as `||/||`, `0/0`, or `1-0-1` are not universal codes; their meaning can vary. They must never be interpreted without confirmation from the prescribing doctor or pharmacist.

<p align="center">
  <img src="docs/images/medicine-marking-examples.png" alt="Illustrative examples of handwritten medicine markings on blister packs and syrup bottle caps" width="850" />
</p>

<p align="center">
  <img src="docs/images/medicine-marking-closeup.png" alt="Close-up illustrative view of handwritten markings on medicine packaging" width="700" />
</p>

---

## The CliniChronos approach

CliniChronos provides a desktop form where clinic staff can enter patient details and the medication instructions supplied by the treating clinician. The application then creates a formatted schedule preview that can be printed or saved as a PDF.

The intended patient benefit is simple:

- Replace ambiguous handwritten shorthand with a clearer, medicine-wise schedule.
- Show the prescribed dose, time of day, food instruction, and treatment duration together.
- Prepare the document in a language the patient can read more comfortably.
- Include the clinic's name, address, and logo for a more recognisable handout.

**CliniChronos organises instructions; it does not prescribe medicines or decide doses.** All medicine names, doses, timings, food instructions, and durations must come from the treating clinician's instructions and be checked before printing.

---

## Features

### Patient and clinic details

- Hospital or clinic name and address.
- Treatment date with a calendar date picker.
- Patient name and optional patient ID.
- Age, gender, and blood group.
- Disease or condition field.
- Severity selection: Low, Medium, or High.
- Doctor name and a signature area on the generated document.

### Medicine schedule entry

- Add multiple medicine entries to one schedule.
- Enter medicine name and dose as supplied by the clinician.
- Set a treatment duration from **1 to 365 days** per medicine.
- Select the food instruction: **After Food** or **Empty Stomach**.
- Select the prescribed time slots currently supported by the interface: **Morning, Afternoon, and Evening**.
- Remove additional medicine rows when needed. At least one medicine row is retained.

### Multilingual interface and schedule labels

The application includes translations for seven interface/document languages:

| Language | Display name |
|---|---|
| English | English |
| Hindi | हिन्दी |
| Tamil | தமிழ் |
| Kannada | ಕನ್ನಡ |
| Chinese | 中文 |
| Japanese | 日本語 |
| Russian | Русский |

The language selector changes the translated labels used by the application and generated schedule. Patient-entered names, medicine names, clinic details, and other free-text values remain as entered.

### Clinic branding

- Select a clinic/hospital logo in PNG, JPG, or JPEG format.
- Preview the selected logo in the form.
- Save clinic name, address, and logo path as defaults for later sessions.
- The logo can be copied into the application's `assets` directory for local use.

### Preview, printing, and PDF export

- Review the generated schedule before printing.
- Print through the operating system's printer dialog.
- Save the schedule as a PDF.
- Use A4 page size with configured print margins.
- The selected clinic logo is embedded in the generated document when available.

### Offline-first operation

- Runs as a local desktop application.
- Does not require a browser, web server, cloud account, or internet connection for its normal workflow.
- Uses a local JSON file for saved clinic defaults.
- Does not currently use a patient database or cloud storage.

---

## How it works

1. **Choose a language** from the language selector.
2. **Enter clinic and patient details.** Add the clinic identity, patient information, treatment date, and doctor name.
3. **Enter the medicines.** For each medicine, enter its name, dose, duration, food instruction, and prescribed time slots.
4. **Generate the schedule.** CliniChronos checks that a patient name and at least one named medicine have been entered, then opens the preview.
5. **Review and provide the handout.** Print the document or save it as a PDF for the patient/caregiver.

---

## Screenshots

Add your own screenshots to `docs/images/screenshots/` using the filenames below. The image references are already placed here; GitHub will display each screenshot once the corresponding file is added.

### 1. Main application window

<!-- Screenshot: full application window showing the overall layout and language selector. -->
![CliniChronos main window](docs/images/screenshots/01-main-window.png)

### 2. Patient and clinic details

<!-- Screenshot: patient form with clinic name, date, patient details and logo area. Use dummy/demo data only. -->
![Patient and clinic details form](docs/images/screenshots/02-patient-details.png)

### 3. Medicine entry section

<!-- Screenshot: multiple medicine rows showing dose, duration, food instruction and time slots. -->
![Medicine entry form](docs/images/screenshots/03-medicine-entry.png)

### 4. Language selection

<!-- Screenshot: language dropdown open or the same form displayed in Hindi or another supported language. -->
![Language selection](docs/images/screenshots/04-language-selection.png)

### 5. Schedule preview

<!-- Screenshot: generated preview before printing or saving as PDF. -->
![Generated schedule preview](docs/images/screenshots/05-schedule-preview.png)

### 6. Exported PDF

<!-- Screenshot: exported A4 PDF opened in a PDF viewer. Use dummy/demo patient data only. -->
![Exported PDF schedule](docs/images/screenshots/06-exported-pdf.png)

> **Privacy note for screenshots:** Use fictional patient names and sample information. Never publish identifiable patient data, real prescriptions, phone numbers, addresses, or medical records in public repository screenshots.

---

## Current implementation note

The codebase includes a day-wise calendar builder that calculates dates and active medicine time slots from the treatment start date and each medicine's duration. In the current version, however, the printable HTML/PDF preview presents a **medicine-wise schedule table** (medicine, dose, time of day, food instruction, and duration); it does not yet render a full date-by-date calendar grid.

The full visual calendar layout is therefore a natural next improvement. This README describes the current working features separately from that planned presentation enhancement.

---

## Technology stack

- **Python** — application logic.
- **PySide6 (Qt 6)** — desktop graphical user interface.
- **Qt Print Support / QPrinter** — print dialog and PDF output.
- **Qt QTextDocument** — HTML-based schedule rendering.
- **HTML and QSS** — printable document layout and desktop styling.
- **JSON** — local clinic-default settings.
- **Python dataclasses** — patient, medicine, and schedule data models.

---

## Project structure

```text
CliniChronos/
├── assets/
│   └── app_icon.ico
├── calendar_builder.py
├── html_renderer.py
├── main.py
├── models.py
├── schedule_dialog.py
├── style.qss
├── translations.py
├── requirements.txt
├── CliniChronos.spec
└── README.md

# Suggested documentation assets to add for GitHub:
docs/
└── images/
    ├── medicine-marking-examples.png
    ├── medicine-marking-closeup.png
    └── screenshots/
        ├── 01-main-window.png
        ├── 02-patient-details.png
        ├── 03-medicine-entry.png
        ├── 04-language-selection.png
        ├── 05-schedule-preview.png
        └── 06-exported-pdf.png
```

---

## Getting started

### Requirements

- Python **3.10 or newer**.
- A desktop environment supported by PySide6.
- The Python dependency listed in `requirements.txt` (currently `PySide6==6.7.2`).

### Download the Software in Release Section

### OR

### 1. Clone the repository

```bash
git clone https://github.com/mrglitchbz2/CliniChronos.git
cd CliniChronos
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```bat
py -m venv .venv
.venv\Scripts\activate.bat
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run CliniChronos

```bash
python main.py
```

Run the command from the directory containing `main.py`.

---

## Local settings and patient data

CliniChronos currently saves clinic defaults in a local `clinic_settings.json` file beside the application, including the clinic name, address, and logo path. A selected permanent logo may be copied into `assets/`.

The current version does **not** include a patient database, patient search, prescription history, login system, multi-user access control, or cloud synchronisation. Patient details are used to build the current preview/document; the application does not provide a persistent patient-record system.

Because the app handles health-related information, run it only on devices and in environments that are appropriately protected. Do not treat local/offline operation by itself as a complete security or regulatory compliance guarantee.

---

## Medical-use and safety notice

CliniChronos is a **documentation and medication-schedule formatting tool**. It is not a diagnostic system, prescribing system, drug-interaction checker, or clinical decision-support system.

- It does not recommend a medicine or calculate a clinically appropriate dose.
- It does not verify whether a medicine, dose, or duration is suitable for a patient.
- It does not interpret handwritten symbols such as `||/||` or `0/0`.
- The treating clinician must provide and verify every medication instruction before the schedule is printed or given to a patient.
- Patients should contact their doctor or pharmacist if any instruction is unclear. They should not guess the meaning of a mark or change a dose themselves.

This software is not a substitute for professional medical judgement or patient counselling.

---

## Roadmap ideas

Potential future improvements — not all are implemented in the current version:

- Render the calculated day-wise calendar as a clear printable grid.
- Add more visual cues (large time-of-day labels, icons, and accessible typography).
- Add additional language translations and review them with native speakers.
- Add patient records, search, and prescription history with appropriate security controls.
- Add role-based access, audit history, backup/restore, and multi-clinic support.
- Add automated tests for scheduling, translations, and PDF output.

---

## Contributing

Contributions, bug reports, and practical suggestions are welcome. When reporting an issue, include:

- Operating system and Python version.
- Steps to reproduce the issue.
- Expected behaviour and actual behaviour.
- A screenshot with all patient-identifying information removed.

Please do not attach real patient records or identifiable medical information to public issues.

---

## License
Boost Software License - Version 1.0 - August 17th, 2003

Permission is hereby granted, free of charge, to any person or organization
obtaining a copy of the software and accompanying documentation covered by
this license (the "Software") to use, reproduce, display, distribute,
execute, and transmit the Software, and to prepare derivative works of the
Software, and to permit third-parties to whom the Software is furnished to
do so, all subject to the following:

The copyright notices in the Software and this entire statement, including
the above license grant, this restriction and the following disclaimer,
must be included in all copies of the Software, in whole or in part, and
all derivative works of the Software, unless such copies or derivative
works are solely in the form of machine-executable object code generated by
a source language processor.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE, TITLE AND NON-INFRINGEMENT. IN NO EVENT
SHALL THE COPYRIGHT HOLDERS OR ANYONE DISTRIBUTING THE SOFTWARE BE LIABLE
FOR ANY DAMAGES OR OTHER LIABILITY, WHETHER IN CONTRACT, TORT OR OTHERWISE,
ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
DEALINGS IN THE SOFTWARE.

---

<p align="center">
  <strong>CliniChronos</strong><br />
  Clearer medication instructions. More confident everyday routines.
</p>
