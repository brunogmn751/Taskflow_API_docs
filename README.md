<p align="center">
  <img src="logo/Taskflow_dark.png" alt="TaskFlow" width="220">
</p>

# TaskFlow API documentation

Public documentation for **TaskFlow**, a REST API for managing projects and tasks. The site is built with [Mintlify](https://mintlify.com) from an OpenAPI spec and from hands-on testing of the live API.

**Live documentation:** 

## What's in the docs

T documentation is made with two goals in mind:

1. **Evaluation:** Helps devs decide whether TaskFlow belongs in their project.
2. **Integration:** Guide devs on making their first requests and building with the API.

| Section | Pages | Purpose |
| --- | --- | --- |
| Getting started | Introduction, Quickstart | What TaskFlow does and a working script in five minutes |
| Learn | Authentication, Concepts | How to authenticate and how projects, tasks, and statuses relate |
| Troubleshooting | Limitations, Errors | Unexpected behaviors and how to fix common errors |
| API reference | One page per endpoint | Generated from `openapi.yaml`, with an interactive playground |

## How the content was researched

Before writing, I tested every endpoint against the live API, including intentionally causing errors. The notes are in [`API_testing_notes.md`](API_testing_notes.md).

While testing I even found behaviors that the spec doesn't document. The [Limitations](pages/Limitations.mdx) page covers them.

## Repository structure

```text
├── docs.json              # Site configuration: theme, colors, navigation
├── openapi.yaml           # API spec used to generate the API reference
├── pages/                 # Documentation pages (MDX)
├── logo/                  # Logos and favicon
├── screenshots/           # Evidence from API testing
├── API_testing_notes.md   # Test log for every endpoint
├── proccess_log.md        # Audience analysis
└── .mintignore            # Keeps notes and READMEs out of the published site
```

