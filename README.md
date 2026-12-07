# BUK-SIWES QOVRS

**SIWES Quality, Organization Vetting and Rating System** — a closed-loop quality assurance system for student industrial placements at the Department of Software Engineering, Bayero University Kano.

Most universities place students in SIWES host organizations with no structured way to check whether the organization is suitable beforehand, or whether the training was worth anything afterwards. QOVRS makes both sides of that loop explicit: organizations are vetted before students can request them, and every completed placement is scored so low-value hosts are visible and can be reviewed or blacklisted.

## The workflow

```
Organization submits profile
        │
        ▼
Departmental vetting  ──►  Approved directory  ──►  Student requests placement
        │                                              │
        ▼                                              ▼
Rejected / needs info                        Supervisor assessment (4 dimensions)
                                                       │
                                                       ▼
                                          Weighted rating aggregation
                                                       │
                                    ┌──────────────────┴──────────────────┐
                                    ▼                                     ▼
                           Rating stays healthy                 Rating falls below threshold
                                                                        │
                                                                        ▼
                                                          Flagged for review → Blacklisted
```

## Roles

| Role | What they can do |
| :--- | :--- |
| **Student** | Submit profile, browse the approved directory, request placements, track placement history |
| **Organization representative** | Submit organization details, proposed training role, and supporting information |
| **Academic supervisor** | Score completed placements on four dimensions and submit assessments |
| **SIWES coordinator** | Vet organizations, manage the approved directory, manage supervisors, review flagged assessments, and maintain the blacklist registry |

## Core features

- **Organization submission and vetting** — structured profile capture plus a departmental decision log, so approvals are evidence-based rather than informal.
- **Approved directory** — students can only request placements from vetted, non-blacklisted organizations.
- **Four-dimension assessment** — skill relevance, supervision adequacy, curriculum alignment, and willingness to recommend the host to future students.
- **Weighted rating aggregation** — organization-level 1–5 star ratings with running averages and full assessment history.
- **Automatic low-rating detection** — organizations below the departmental threshold are flagged for formal review.
- **Blacklist registry** — coordinators can bar an organization and keep it out of future placement cycles.
- **Role-scoped dashboards** — each role sees only the actions and records relevant to it.
- **Companion Google Apps Script generators** — `Create_Questionnaire_Form.gs` and `Create_Student_Questionnaire.gs` build the requirements-elicitation forms used to gather input from coordinators, supervisors, students, and host organizations during design.

## Tech stack

| Layer | Choice |
| :--- | :--- |
| Framework | Django 6.1 (MVT, ORM, auth, forms, admin) |
| Language | Python 3.14+ |
| Database | SQLite for development; PostgreSQL/MySQL supported through the Django ORM |
| UI | Django templates, Tailwind CSS, server-rendered pages with progressive enhancement |
| Packaging | `uv` |

## Project structure

```
qvrs_project/     Django project settings and root URLs
accounts/         Custom user model (4 roles), registration, login, role decorators
organisations/    Organization profiles, vetting records, training opportunities
placements/       Placement requests, approvals, active placements
assesments/       Supervisor assessments, rating aggregation, flagging, blacklist
templates/        Role-specific pages and shared layout
```

## Running locally

**Requirements:** Python 3.14+ and [`uv`](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/ahmadktn/qvrs-latest.git
cd qvrs-latest

uv sync
uv run python manage.py migrate
uv run python manage.py seed_db
uv run python manage.py runserver
```

Open <http://127.0.0.1:8000>.

The seed command creates realistic demo data and these accounts (all passwords `password123`):

| Username | Role |
| :--- | :--- |
| `coordinator` | SIWES Coordinator |
| `dr_usman` | Academic Supervisor |
| `dr_aminu` | Academic Supervisor |
| `student1` | Student |
| `student2` | Student |

Run the test suite with:

```bash
uv run python manage.py test
```

## Documentation

- [`IMPLEMENTATION_PLAN.md`](IMPLEMENTATION_PLAN.md) — architecture, data model, role permissions, and state machines.
- [`CHAPTER_FOUR_IMPLEMENTATION_AND_TESTING.md`](CHAPTER_FOUR_IMPLEMENTATION_AND_TESTING.md) — implementation notes and testing evidence.
- `BUK-SIWES QOVRS Chapter-3.docx` — system analysis and design chapter.

## Deployment notes

`qvrs_project/settings.py` currently contains development defaults (`DEBUG = True`, a local `SECRET_KEY`, empty `ALLOWED_HOSTS`). Before deploying anywhere public, read `SECRET_KEY` and `DEBUG` from environment variables, set `ALLOWED_HOSTS`, and run `manage.py check --deploy`.
