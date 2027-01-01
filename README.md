# pipelines

The steps that every repository of the team repeats, kept once.

| What | How it is used |
| --- | --- |
| `setup-node-project` | a step: Node and the packages of one folder |
| `.github/workflows/node-build.yml` | a whole job: installs, builds and keeps the result |

```yaml
jobs:
  web:
    uses: the-blog-team/pipelines/.github/workflows/node-build.yml@v2
    with:
      directory: web
      artifact: web
```

## Versions

A version never moves: a rule of this repository refuses it. Every change is a new number, and a line here that says what to do before taking it. Each project takes it when it wants, in a pull request of its own.

| Version | What changed | Before you take it |
| --- | --- | --- |
| `v2` | `npm run lint` runs before the build | the project needs a `lint` script |
| `v1` | the first one | |

## Who looks after this

Ana. A question or a change is a pull request here, and she answers it the same day.
