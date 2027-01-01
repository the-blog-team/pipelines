# pipelines

The steps that every repository of the team repeats, kept once.

| What | How it is used |
| --- | --- |
| `setup-node-project` | a step: Node and the packages of one folder |
| `.github/workflows/node-build.yml` | a whole job: installs, builds and keeps the result |

```yaml
jobs:
  web:
    uses: the-blog-team/pipelines/.github/workflows/node-build.yml@v1
    with:
      directory: web
      artifact: web
```

## Versions

`v1` moves forward with every change that asks nothing of the projects that use it. A change that can turn one of them red is a new number: `v2`, and a line here that says what to do first.

## Who looks after this

Ana. A question or a change is a pull request here, and she answers it the same day.
