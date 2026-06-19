# University-Examination-Management-System
Database Design — University Examination Management System

DBMS design project for a CDAC coursework assignment (paired with the SQL/MongoDB modules I was doing in June). The brief: design a database for a university that runs exams across multiple affiliated colleges, degrees, subjects, and exam centres — without writing a single line of application code, just the data model itself.

I'm a BTech Biomedical Engineering student (VIT Mumbai), not actually heading into the bio field — most of my CS/data work right now is in service of a finance/quant track, so this was also a chance to get comfortable with relational modeling beyond just writing SQL queries, which is something I'll need later for trading-data work and eventually for an MSc Finance application.

## What's in this repo

- ER_Vidyanidhi_University.pdf — entity-relationship diagram (Chen notation, PK/FK marked)
- University_Table_Design.xlsx — full table structure: columns, data types, keys, relationships, normalization notes, and sample department-level reports the schema supports
- Project_Brief.pdf — original assignment requirements

## Design process

The brief reads like a normal stakeholder requirements doc — a paragraph of prose with the actual data needs buried in it. First pass was just underlining nouns: Student, College, Degree, Subject, Exam Centre all clearly needed their own table since each carries independent facts. The less obvious calls were:

*Sections under Subjects* — the brief says a subject "may have up to two sections." I gave Section its own table with a Subject_ID foreign key rather than just adding Section_A / Section_B columns to Subject, since each section can have its own type (Theory/Practical) and that's exactly the kind of repeating-group problem 1NF exists to kill.

*Degree ↔️ Subject is many-to-many* — a subject (say, Maths) gets taught across multiple degree programmes, and a degree obviously has many subjects. Relational tables can't store M:N directly, so I resolved it into a junction table, CURRICULUM, which also turned out to be the right place to put Semester, since which semester a subject falls in genuinely depends on the combination of degree and subject, not either alone.

*Marks were the trickiest part.* My first instinct was to put a Marks column directly on Student, but that breaks the moment a student has more than one subject — you'd end up with Marks_Subject1, Marks_Subject2, ... columns, which is the single most common normalization mistake in these assignments. Instead, marks live in STUDENT_RESULT, which resolves the real relationship: a Student takes a specific scheduled exam (EXAM_SCHEDULE, itself a Subject + Centre + Date combination) and earns one result for it.

*Fees got their own table* rather than a column on Student, since a student can pay multiple times across academic years — same one-to-many reasoning as the rest of the schema.

## Normalization

Went through 1NF → 2NF → 3NF explicitly rather than just asserting "this is normalized" (full reasoning is in the Normalization sheet of the Excel file):
- *1NF*: no repeating groups — sections and results both got pulled out into their own rows instead of being crammed into parent tables.
- *2NF*: relevant for the one composite-key table, CURRICULUM — Semester depends on the full (Degree, Subject) pair, not a partial key.
- *3NF*: no transitive dependencies — College_Name only exists in COLLEGE, never duplicated onto Student; same for centre and subject details. Every fact lives in exactly one place.

## If I were extending this

The brief explicitly leaves room for added scope. Things I'd add with more time:
- A STAFF/INVIGILATOR entity, since exam centres need invigilators assigned per slot — currently out of scope but a natural extension
- A REVALUATION table to track re-check requests against STUDENT_RESULT
- Audit columns (created_at, updated_at) on transactional tables like FEE_PAYMENT and STUDENT_RESULT for a real production system

## Tech / tools used

ER diagram and schema designed by hand on paper first, then formalized — diagram rendered with Graphviz, table structure built in Excel with openpyxl for clean formatting. No ORM/code layer since the assignment scope is schema design, not implementation.
