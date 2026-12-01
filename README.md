<p align="center">
  <a href="https://astrona.io/courses/git-fundamentals">
    <img src="https://astrona.io/courses/git-fundamentals/banner.svg" alt="Git Fundamentals: course domains on Astrona" width="100%">
  </a>
</p>

# ATP025 — Git Fundamentals

An Astrona **training path**: a course track that groups training series
(`ATSxxx`) as its domains. Each stage in `path.yaml` is one domain and points
at the repository that teaches it. Git Fundamentals is an Astrona course, not
a certification exam, so the domains and weights are Astrona's own and
`examPreparation` is off.

The course is for beginners who have never used version control. It explains
why before how, teaches one command at a time with its real output, and
always shows how to undo a change. It uses `git switch` and `git restore`, and
names `git checkout` only so learners recognise it.

| Stage | Domain | Weight | Content | Status |
| --- | --- | --- | --- | --- |
| STG001 | Getting Started | 10 % | [ATS130](https://github.com/astrona-io/ATS130) | Alpha, labs not yet run with `astrona test` |
| STG002 | Your First Repository | 25 % | [ATS131](https://github.com/astrona-io/ATS131) | Alpha, labs not yet run with `astrona test` |
| STG003 | Reading History | 15 % | [ATS132](https://github.com/astrona-io/ATS132) | Alpha, labs not yet run with `astrona test` |
| STG004 | Undoing Mistakes | 15 % | [ATS133](https://github.com/astrona-io/ATS133) | Alpha, labs not yet run with `astrona test` |
| STG005 | Branches And Merging | 20 % | [ATS134](https://github.com/astrona-io/ATS134) | Alpha, labs not yet run with `astrona test` |
| STG006 | Working With Others | 15 % | [ATS135](https://github.com/astrona-io/ATS135) | Alpha, labs not yet run with `astrona test` |

Lab runtime: every playground and lab is a QEMU virtual machine with Ubuntu
24.04 and Git 2.43; the learner works as the normal user `student`. Labs that
need a server (Working With Others) run Gitea inside the VM, pinned to one
version and checked against its published SHA-256. The source for every fact
is the Git documentation, <https://git-scm.com/docs>.

Out of scope: email and patch workflows, submodules, worktrees, plumbing
commands, server administration and filter-branch.

The site picks it up through [astrona-content](https://github.com/astrona-io/astrona-content):
a file in `courses/` that points at this repository, and the content sync
builds the course — one section per stage, one module per `modules:` entry
of the stage repository's `astrona.yaml`, with the readings, playgrounds and
labs each module lists.
