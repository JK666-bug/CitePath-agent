source# CitePath

- **Course** COMP7608B Large Language Models
- **Group** 41
- **Members** Jiang Kai, Shi Junying, Tao Yu, and Peng Luhan
- **Submission version** `CitePath-G41-20261124`

CitePath helps students turn course PDFs into chapter-based study plans. It supports reading, adaptive practice, chapter exams, and PDF Q&A with page citations. When availability or progress changes, students can preview a new schedule for their remaining work before publishing it to the calendar.

The submission contains the application source from `develop` at `7de948e9845ad9bc36598d84426d56db23ad83f3`, together with the submission configuration, sample inputs, and evaluation materials. Use the source snapshot included in the submission ZIP to reproduce this version.

## 1. Requirements

| Component | Requirements |
| --- | --- |
| Development environment | Python 3.11, Node.js 20.19+ in the 20.x series or 22.12+, npm, and Docker with Compose v2 or later. The recorded evaluation used macOS arm64, Python 3.11.18, Node.js 26.13.0, npm 11.20.0, and Docker Compose 5.6.0. |
| Backend | FastAPI 0.136.1, Uvicorn 0.46.0, LangChain 1.5.0, LangGraph 1.2.22, Docling 2.146.0, PyMuPDF 1.26.5, FastEmbed 0.7.4, and PyMilvus 2.6.2. See [backend requirements](backend/requirements.txt) for the full list. |
| Frontend | React 19.3.1, Vite 8.3.4, and TypeScript 6.0.3. Install the locked versions with `npm ci`. [Dependency lockfile](frontend/package-lock.json) |
| Local services | MySQL 8.4 stores accounts and study state. Milvus 3.0.3 stores the retrieval index and uses etcd 3.5.25 and MinIO. [Docker Compose configuration](docker-compose.yml) |
| Sample data and model downloads | Three sample PDFs are supplied. The first setup requires internet access to obtain images, packages, and model weights. PDF processing uses Docling layout analysis, `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` embeddings, and optional `Xenova/ms-marco-MiniLM-L-6-v2` reranking. [Sample PDF sources](data/course-pdf-attribution.md) |
| Model access | Configure either the HKU student API or DeepSeek. The HKU defaults are deployment `gpt-4.1-mini` and API version `2025-04-01-preview`. HKU requires valid student API access and quota. DeepSeek defaults to `deepseek-flash` and requires an API key and available balance. Provider charges may apply. The application uses temperature 0. |
| Hardware | The application can run on a CPU. The evaluation machine allocated about 8 GiB of RAM to Docker. Allow several gigabytes of disk space for images, Python packages, and model caches. |

## 2. Setup and launch

The following commands use a macOS or Linux shell. See the [access and configuration guide](submission/access-configuration.md) for Windows PowerShell and for running alongside an existing installation.

From the repository root, generate the local environment files.

```bash
python3.11 tools/configure_local.py
```

Open `backend/.env`. For HKU, keep `LLM_PROVIDER=hku` and set `HKU_API_KEY`. For DeepSeek, set `LLM_PROVIDER=deepseek` and `DEEPSEEK_API_KEY`. The same file contains the deployment or model name. The setup script generates local MySQL and object storage credentials and stops if either environment file already exists.

Start the data services from the repository root. Import the schema for a fresh database.

```bash
docker compose up -d --wait mysql milvus
docker compose exec -T mysql sh -c 'export MYSQL_PWD="$MYSQL_PASSWORD"; exec mysql -u "$MYSQL_USER" "$MYSQL_DATABASE"' < backend/db/schema.sql
```

Start the backend in the first terminal. The application entry point is `app` in `backend/main.py`.

```bash
cd backend
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip check
.venv/bin/python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

In a second terminal, return to the repository root and start the frontend. Its entry point is `frontend/src/main.tsx`.

```bash
cd frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 5173
```

Open [CitePath](http://127.0.0.1:5173/) and register a test account. The [API health endpoint](http://127.0.0.1:8000/api/health) checks whether the backend responds. The [model ping endpoint](http://127.0.0.1:8000/api/agent/ping) sends a request to the configured model provider.

The first PDF upload may trigger model downloads. To load the PDF parser and embedding model in advance, run `backend/.venv/bin/python tools/warm_model_cache.py` from the repository root.

## 3. Evaluation

The [evaluation guide](evaluation/README.md) specifies the browser procedures, expected outcomes, and recorded results. With the application running, execute the API acceptance suite from the repository root. It calls the configured model, creates a test account and course, and attempts to delete the course at the end.

```bash
backend/.venv/bin/python -B evaluation/verify_application.py --output evaluation/local-application.json
```

Run the following commands from the repository root to build the frontend, run the backend tests with MySQL coverage, and compare the two planning modes. The planner comparison uses a model double by default. The `--live` option calls the configured model and may incur charges.

```bash
(cd frontend && npm run build)
(cd backend && CITEPATH_SYNC_MYSQL_TESTS=1 .venv/bin/python -B -m unittest discover -s tests -v)
(cd backend && .venv/bin/python -B tools/evaluate_planner.py --output ../evaluation/local-planner-mock.json)
(cd backend && .venv/bin/python -B tools/evaluate_planner.py --live --output ../evaluation/local-planner-live.json)
```

## 4. Submission materials

- [Evaluation guide](evaluation/README.md) covers procedures, pass criteria, and execution records.
- [Access and configuration](submission/access-configuration.md) documents environment setup, limitations, and the location of runtime prompts.
- [AI use declaration](submission/ai-use-declaration.md) identifies the tools, models, and use cases.
- [Sample PDF sources and licenses](data/course-pdf-attribution.md) identifies the example inputs and their redistribution terms.


## 5. Screenshot Gallery

The following 32 screenshots document the observed frontend pages and states on 25 November 2026: 25 from an existing account and 7 from a newly registered account. They illustrate the interface and do not establish that every function passed testing. See the [screenshot index and coverage notes](Frontend_Screenshots/Screenshot_Index.md) for routes and excluded states.


### Existing Account

#### 001 My Courses

![My Courses](Frontend_Screenshots/01_Existing_Account/001_My_Courses.png)

The dashboard summarizes course materials and progress. Database Indexing Test shows 14% complete and six tasks left.

#### 002 Study Calendar

![Study Calendar](Frontend_Screenshots/01_Existing_Account/002_Study_Calendar.png)

The November 2026 calendar organizes reading, practice, and review tasks. No tasks are scheduled on the visible grid.

#### 003 Create a Course

![Create a Course](Frontend_Screenshots/01_Existing_Account/003_New_Course.png)

The form collects course details, study dates, and PDF materials. The start date is prefilled, with the course name, deadline, and materials unset.

#### 004 Create a Course: Calendar Dates

![Create a Course: Calendar Dates](Frontend_Screenshots/01_Existing_Account/004_New_Course_Date_Fields.png)

This section adds course milestones. One blank event and date row is open in the unsaved form.

#### 005 Course Plan

![Course Plan](Frontend_Screenshots/01_Existing_Account/005_Course_Plan.png)

The plan shows chapter activities and course progress. Three chapters are listed, with one of seven tasks complete.

#### 006 Plan History

![Plan History](Frontend_Screenshots/01_Existing_Account/006_Plan_History.png)

This expanded section lists saved plan snapshots for review. Version 1 is available.

#### 007 Plan Version 1

![Plan Version 1](Frontend_Screenshots/01_Existing_Account/007_Plan_Version.png)

The read-only snapshot shows why the plan was created and which tasks it contained. The rationale and task list are expanded.

#### 008 Start Practice Options

![Start Practice Options](Frontend_Screenshots/01_Existing_Account/008_Practice_Start_Options.png)

The dialog offers a choice of practice modes. Default mastery and custom practice are displayed.

#### 009 Study Time Entry

![Study Time Entry](Frontend_Screenshots/01_Existing_Account/009_Study_Time_Form.png)

This form records actual study minutes for a completed task. The Chapter 1 Practice row shows an unsaved time entry field.

#### 010 Chapter 1 PDF Reading

![Chapter 1 PDF Reading](Frontend_Screenshots/01_Existing_Account/010_Chapter_1_PDF_Reading.png)

The chapter reader opens the assigned source material. Page 1 shows indexing basics and search keys.

#### 011 Chapter 2 PDF Reading

![Chapter 2 PDF Reading](Frontend_Screenshots/01_Existing_Account/011_Chapter_2_PDF_Reading.png)

The chapter reader shows the relevant lecture slide. Page 2 covers criteria for evaluating index quality.

#### 012 Chapter 3 PDF Reading

![Chapter 3 PDF Reading](Frontend_Screenshots/01_Existing_Account/012_Chapter_3_PDF_Reading.png)

The chapter reader displays the material for the classification task. Page 3 introduces ordered, primary, and secondary indexes.

#### 013 Course Information

![Course Information](Frontend_Screenshots/01_Existing_Account/013_Course_Information.png)

This tab lists course settings, materials, and chapter controls. One seven-page PDF is listed and scheduling preferences are unset.

#### 014 Study Settings

![Study Settings](Frontend_Screenshots/01_Existing_Account/014_Study_Settings.png)

The open editor provides study dates, daily study time, and study-day controls. The Days off and Priority chapters sections are collapsed.

#### 015 Expanded Study Settings

![Expanded Study Settings](Frontend_Screenshots/01_Existing_Account/015_Study_Settings_Expanded.png)

The scheduling editor exposes additional planning controls. Days off, chapter priorities, and planning method options are visible.

#### 016 Exam Cases

![Exam Cases](Frontend_Screenshots/01_Existing_Account/016_Exam_Cases.png)

This tab accepts sample exam PDFs to guide question style. The case list is empty and no file is selected.

#### 017 Notes and Cheatsheets

![Notes and Cheatsheets](Frontend_Screenshots/01_Existing_Account/017_Notes.png)

This tab prepares study notes or cheatsheets from lecture PDFs. Study notes is selected with one PDF checked and a layout preview visible.

#### 018 Questions and Answers

![Questions and Answers](Frontend_Screenshots/01_Existing_Account/018_Questions_And_Answers.png)

The Q&A tab displays saved conversations about course materials. The open response is labeled Insufficient evidence and concerns a PostgreSQL hash function.

#### 019 Chapter 1 Report History

![Chapter 1 Report History](Frontend_Screenshots/01_Existing_Account/019_Chapter_1_Report_History.png)

This page lists saved chapter results. It shows one finished Practice round with 12 correct and four wrong answers, and no finished exams.

#### 020 Chapter 1 Practice Report

![Chapter 1 Practice Report](Frontend_Screenshots/01_Existing_Account/020_Chapter_1_Practice_Report_1.png)

The report displays concept progress and individual answers from the completed round. Its summary shows 12 correct and four wrong out of 16.

#### 021 Chapter 1 Practice Report: Wrong Only

![Chapter 1 Practice Report: Wrong Only](Frontend_Screenshots/01_Existing_Account/021_Chapter_1_Practice_Report_Wrong_Only.png)

The Wrong only filter focuses review on missed questions. Four incorrectly answered items are displayed beneath the overall score.

#### 022 Chapter 2 Report History

![Chapter 2 Report History](Frontend_Screenshots/01_Existing_Account/022_Chapter_2_Report_History.png)

This page lists completed Chapter 2 activities. The Exam is listed at 75% and marked Not passed, with no finished Practice round.

#### 023 Chapter 2 Exam Report

![Chapter 2 Exam Report](Frontend_Screenshots/01_Existing_Account/023_Chapter_2_Exam_Report_1.png)

This report compares submitted and expected answers. It shows six of eight correct, a score of 75%, and a Not passed result.

#### 024 Chapter 2 Exam Report: Wrong Only

![Chapter 2 Exam Report: Wrong Only](Frontend_Screenshots/01_Existing_Account/024_Chapter_2_Exam_Report_Wrong_Only.png)

The Wrong only filter shows the two missed access-time questions. The submitted answers, expected answers, and feedback are visible.

#### 025 Chapter 3 Report History

![Chapter 3 Report History](Frontend_Screenshots/01_Existing_Account/025_Chapter_3_Report_History.png)

This page lists any completed attempts for the index classification chapter. Both Practice and Exams show empty states.

### New Account

#### 001 Sign In

![Sign In](Frontend_Screenshots/02_New_Account/001_Sign_In.png)

This form is used to sign in or open registration. Its fields are blank and the Create an account link is visible.

#### 002 Create an Account

![Create an Account](Frontend_Screenshots/02_New_Account/002_Register.png)

This registration page collects the details needed to create an account. All fields are blank and no validation warnings are shown.

#### 003 Registration: Required-Field Validation

![Registration: Required-Field Validation](Frontend_Screenshots/02_New_Account/003_Register_Validation.png)

This state shows which fields must be completed. Inline warnings appear beneath all three empty fields.

#### 004 My Courses: Empty State

![My Courses: Empty State](Frontend_Screenshots/02_New_Account/004_My_Courses.png)

The new-account dashboard shows zero courses and zero saved materials. It offers a button to create the first course.

#### 005 Study Calendar: Empty State

![Study Calendar: Empty State](Frontend_Screenshots/02_New_Account/005_Study_Calendar.png)

The November 2026 grid shows where planned work would appear. No study plan or scheduled tasks are shown.

#### 006 Create a Course

![Create a Course](Frontend_Screenshots/02_New_Account/006_New_Course.png)

The course setup form is open from the empty dashboard. The start date is prefilled, with the name, deadline, and materials unset.

#### 007 Create a Course: Calendar Dates

![Create a Course: Calendar Dates](Frontend_Screenshots/02_New_Account/007_New_Course_Date_Fields.png)

The optional calendar section is open for adding a milestone. One blank event and date row is visible in the unsaved form.
