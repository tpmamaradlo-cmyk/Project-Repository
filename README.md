# Student Requirement Tracker

A planned Python data insights application that helps students record, view, update, search, and remove school requirements while generating workload statistics and deadline insights.

## Team Members & Roles
- **TRAMS MAMARADLO** — Team Lead (GitHub repository setup, KHub submission, proposal coordination)
- **ROY JOSE MANANGAN** — Documentor (Task schedule, proposal formatting, wireframes & flowchart)
- **RALFY KEIFER CEREZO** — Timeline and Project Checker (Data fields, validation rules, statistical logic, rubric & accuracy check)

## Data Fields
Each requirement record stores three core fields:
- `subject` — Academic subject name or code
- `title` — Name or description of the requirement
- `due_date` — Target submission date (`YYYY-MM-DD`)

## Planned Features
- **CRUD Operations:** Add new requirements, view saved requirements, update details, and remove completed or unwanted items.
- **Data Processing:** Search by keyword/subject, filter by subject, and sort by due date or subject.
- **Descriptive Statistics & Insights:** Calculate total requirements, counts per subject, average/min/max/range across subjects, and upcoming deadlines.
- **Persistent Storage & Validation:** Save and load records using JSON (`data/requirements.json`) with input and date validation.

## Repository Structure
- `README.md` — Project overview and repository guide
- `docs/project_proposal.md` — Milestone 1 project proposal draft
- `docs/wireframe.png` — Application wireframes and program flowchart
- `docs/task_schedule.md` — Task schedule and member assignments
- `data/` — Sample JSON dataset / storage location

## Milestone 1 Status
Conceptualization, planning, wireframing, and documentation are in progress for Milestone 1. Actual Python program implementation will follow in succeeding quarters.
