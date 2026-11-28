# Deploy School Timetable Generator on Railway

Build school timetables with an AI timetabler and OR-Tools solver

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/school-timetable-generator)

## About

School Timetable Generator is a web app that builds a whole-school timetable from a step-by-step setup of classes, teachers, rooms, subjects and student groups. An OR-Tools solver places the lessons while an AI timetabler talks the committee through any conflicts, then teachers and students open the published timetable and download PDFs.

Each school runs its own deployment: one Python web service built from the included Dockerfile. Attach a volume at /data so the saved setup, generation runs and published timetable survive redeploys. Set SECRET_KEY and separate access codes for the committee, teachers and students, then choose an AI provider (Anthropic, OpenAI or OpenRouter) and add its API key, or set AI_PROVIDER=mock to try the whole flow without one. The solver uses every vCPU it is given, so more CPU gives better timetables in the same solve time; about 1 GB of memory is enough for a 1,500-student school.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| timetable_generator | [twahidin/timetable_generator](https://github.com/twahidin/timetable_generator) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port gunicorn listens on; matches the public HTTP proxy. |
| `AI_MODEL` | claude-opus-5-5 | - |
| `SECRET_KEY` | (secret) | - |
| `AI_PROVIDER` | mock | - |
| `SOLVE_SECONDS` | 300 | - |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, HTML, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/school-timetable-generator)
