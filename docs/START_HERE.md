# Start Here

Network Security Lab is a beginner course for understanding networking and
defensive security. It is not a penetration-testing service or a guide to
testing systems without permission.

## Who this is for

Start here if you are new to networking, Linux, or ethical security and want a
structured path. You need a computer, a text editor, and an internet connection
to read the material. The first published exercise uses only information from
your own computer; later lessons will state any operating-system or lab
requirements before asking you to install tools.

## Current progress and first lesson

The course plan is intentionally ahead of the written material. At the time of
writing, the generated [roadmap](../ROADMAP.md) lists the published lessons and
the lessons still to come. Begin with:

1. [What is computer networking?](../lessons/00-getting-started/01-introduction/01-what-is-computer-networking.md)
2. Its optional practice code in the lesson's `code/` directory
3. The next published lesson shown in the roadmap

The [latest PDF release](../README.md#download-the-course-as-a-pdf) is a
convenient snapshot. The repository is the current source when the two differ.

## Learn safely

Use only your own computer, an isolated practice lab, intentionally vulnerable
training material, or systems for which you have written permission. Do not
scan, probe, attack, or access third-party systems. A command in a lesson is
not permission to use it outside those boundaries.

If a planned topic needs a tool or operating-system-specific setup, wait for
its published lesson rather than applying a command from another source to a
real system.

## How the course stays in sync

[`course.yml`](../course.yml) is the course plan and source of truth.
Maintainers add or update a lesson there, then run the supplied scripts to
generate [`ROADMAP.md`](../ROADMAP.md), validate the lesson paths, and build the
PDF. Do not hand-edit the generated roadmap.

```bash
pip install -r scripts/requirements.txt
python scripts/validate.py
python scripts/build_roadmap.py
python scripts/build_pdf.py
```

Run these commands from the repository root. `build_pdf.py` is optional when
you only need to validate lesson structure.

## Ask, report, or contribute

Lesson content is maintained by Coding Moves. Use a
[lesson-feedback issue](https://github.com/Coding-Moves/network-security-lab/issues/new?template=lesson-feedback.yml) to point
out an error, unclear explanation, or broken link. To contribute a community
project, follow [CONTRIBUTING.md](../CONTRIBUTING.md). The project and lesson
paths have different contribution rules, so please read that guide before
opening a pull request.

## Licensing

Written lessons are [CC BY 4.0](../LICENSE-CONTENT.md), which requires
attribution. Code and scripts are [MIT](../LICENSE). Check the relevant license
before reusing material.
