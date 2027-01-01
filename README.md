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

`v1` moves forward with every change that asks nothing of the projects that use it. A change that can turn one of them red is a new number: `v2`, and a line here that says what to do first.

| Version | What changed | Before you take it |
| --- | --- | --- |
| `v2` | `npm run lint` runs before the build | the project needs a `lint` script |
| `v1` | the first one | |

A tag can move. To decide for yourself when a change arrives, write the commit: `node-build.yml@<commit> # v2`.

## Who looks after this

Ana. A question or a change is a pull request here, and she answers it the same day.
