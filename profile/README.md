# Our North Star

**One team. Trusted partners. Data and technology that help science serve New Mexico.**

Data Integration Group is part of Data Services, one of three programs (with GIS and IT) in the Bureau's Geoscience Data and Technology Services (GDTS) group. The North Star gives us a shared direction, not a route. Each program sets its own plans and roadmaps under it.

### Why we exist
The Bureau's mission is turning scientific research into knowledge that serves the state. We work at both ends of it:
- **We enable the research:** tools, systems, and support so scientists and staff can do their best work.
- **We deliver the knowledge:** reliable data, maps, and digital services for researchers, decision-makers, communities, and the public.

### How we work
1. Start with the people we serve
2. Work openly as one team
3. Empower people, own outcomes
4. Focus on outcomes, not process
5. Keep it simple and sustainable
6. Learn and improve
7. Do less, better

### Before we commit
For any request or idea, we ask:
1. Who does it serve, and what will it let them do?
2. Is it among the most valuable things we could do now?
3. Can we sustain it with the people and budget we have?
4. Is there a simpler way to get the same result?

### Working with us
What you can expect: we listen first, explain options clearly, follow through, are open about priorities, and build things that last.

What we ask: **bring us in early**, when you're planning a project, exploring an idea, or facing a problem. That's when our input does the most good and costs the least.

> We measure ourselves not by the technology we deliver, but by the people we enable, the trust we build, and the value that lasts.

---

# Software Development Policies

## Python
- All Python projects shall use the [psf "black" code formatter](https://github.com/psf/black) or the [ruff linter](https://docs.astral.sh/ruff/) and the [mypy type checker](https://github.com/python/mypy).
    - All linting and type checking shall be performed in pre-commit hooks and GitHub Actions.
    - Badges shall be added to the project's README file for linting and type checking. 
- All Python projects shall use [pre-commit hooks](https://pre-commit.com/) for linting, type checking, and formatting.
    - Formatting shall be done in pre-commit hooks so that linting and type checking are done on formatted code and the git history is clean.
- All Python projects shall have unittests that execute automatically on pull requests to pre-production and main branches
- All Python projects shall follow this [style guide](python_style_guide.md).
- Follow the [Zen of Python](https://en.wikipedia.org/wiki/Zen_of_Python).
- All Python classes and functions shall have type hints and doc strings, no matter how trivial (e.g. a function doesn't return anything: `def f(...) -> None:`)

## API
- All endpoints shall use `kebab-case`.
- All fields in responses shall use `snake_case`.

## Web Development
- Web applications shall be built using React.
- Web applications should be built using a React metaframework; Refine.dev is preferred.
- Web applications shall use MaterialUI or PrimeReact as a UI component library.
- Web applications shall be bundled using Vite.

## Database
- PostgreSQL shall be used for all projects.
    - Extensions, such as PostGIS and TimescaleDB, may be used in conjunction with PostgreSQL.
- Databases shall be maintained such that they are never using an EOL version.

## Git & Collaboration
- Git commits shall follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) standards.
- All default branches shall be named `main`.
- All base staging branches shall be named `staging`.
    - All users shall base their development branches off of `staging`.
    - When ready, a pull request shall be opened from a user's development branch into `staging`. After mergeing with `staging`, all project participants shall pull the latest `staging` updates to their local environments, merge those changes to their development branches, and resolve merge conflicts.
- All tests must pass before a development branch can be merged with `staging`.
- All merge conflicts must be resolved before a development branch can be merged with `staging`.
