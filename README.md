<p align="center">
  <img src="logo/TaskFlow_dark.png" alt="TaskFlow" width="220">
</p>

# TaskFlow API documentation

Public documentation for **TaskFlow**, a REST API for managing projects and tasks. The site is built with [Mintlify](https://mintlify.com) from an OpenAPI spec and from hands-on testing of the live API.

**Live documentation:** https://bruno-azevedo.mintlify.site/

## About the process

I started out by reading the OpenAPI YAML file and listing what the API does and what it doesn't do. I then tested every endpoint against the live API with Insomnia, including error cases: missing fields, empty strings, invalid IDs, a wrong status casing, and requests without an API key. I logged every request and response in API_testing_notes.md. Testing showed some behaviors that weren't documented:

- All data is erased when the API goes idle.
- An empty PATCH body returns 200 instead of 400.
- Status values are case-sensitive.

Before writing I took some time to define the audience the documentation would target: developers building bots, back ends, and automations, who know HTTP and JSON but nothing about TaskFlow. Then I had Claude write me a guide on how .mdx was different from the usual markdown and how to customize the page.

### Structure and content decisions

- The Introduction answers "what is this and is it for me", readers evaluate whether the API fits their project, then integrate it. Quickstart, Authentication, and Concepts cover integration. Limitations and Errors are for troubleshooting.
- A dedicated Limitations page lays out everything I learned from testing. Each limitation is written as "what happens, and what to do about it". I also linked it from the Introduction, so someone evaluating the API sees it before they invest time, even though those are most probably consequences of the hosting and not the API itself.
- Real error messages. The Errors page uses the exact messages I got from the API, because developers usually arrive by pasting an error into search.
- A runnable JavaScript quickstart. The reader builds one Node.js script that goes through the whole workflow. A small helper function adds the API key and surfaces error messages. IDs pass from one step to the next through variables, and every step shows the expected response. If I had more time I would make the guide available in languages other than JavaScript.
- I created a custom logo and favicon. I chose a three-color palette that worked for both light and dark mode. I kept only the contextual menu options that fit a small API site.



## What's in the docs

The documentation is made with two goals in mind:

1. **Evaluation:** Help devs decide whether TaskFlow belongs in their project.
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
├── docs.json              # Website config
├── openapi.yaml           # API spec used to generate the API reference
├── pages/                 # Documentation pages (MDX)
├── logo/                  # Logos and favicon
├── screenshots/           # Evidence from API testing
├── API_testing_notes.md   # Test log for every endpoint
├── process_log.md        # Audience analysis
└── .mintignore            # Keeps notes and READMEs out of the published site
```

