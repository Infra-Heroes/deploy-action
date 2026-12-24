# Deploy to Infra-Heroes

Deploys your app to [Infra-Heroes](https://infra-heroes.de) from a GitHub workflow with [heroctl](https://infra-heroes.de/docs#commands).

1. Create a deploy token and store it as the repository secret `HERO_TOKEN`:
   ```bash
   heroctl tokens create --name github --scope deploy
   ```
2. Add `hero.toml` to your repository and create the project once (`heroctl projects create my-project`).
3. Add the workflow:

```yaml
name: Deploy to Infra-Heroes
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: infra-heroes/deploy-action@v1
        with:
          token: ${{ secrets.HERO_TOKEN }}
          project: my-project
```

| Input | Required | Default | |
|---|---|---|---|
| `token` | yes | | Deploy token |
| `project` | yes | | Project name |
| `image` | no | | Deploy this existing image instead of building (public or hero registry) |
| `working-directory` | no | `.` | Directory with `hero.toml` |
| `heroctl-version` | no | `v1.36.0` | heroctl release |

The action first runs `heroctl validate` (problems in `hero.toml` show as annotations), then deploys and writes a summary to the job page.

Output `url`: the public URL of the app, empty for an internal app.

Without `image` the action builds the Docker image from your repository on the runner and pushes it to the Infra-Heroes registry; Docker is preinstalled on `ubuntu-latest`.

## Previews were removed

Pull request previews (`preview: true`) no longer exist. A workflow that still sets it stops with an error and deploys nothing; delete that workflow. Remove a preview that still exists by hand:

```bash
heroctl deployments delete my-app-pr-12 --project my-project
heroctl db list --project my-project          # a preview's databases are its own: heroctl db destroy <name>
```

To look at a new version before it goes live, use `heroctl deploy --stage`.

## Woodpecker and Forgejo

The action is GitHub only. On Woodpecker (Forgejo, Gitea, Codeberg) call heroctl yourself:

```yaml
# .woodpecker/deploy.yml
when:
  event: push
  branch: main

steps:
  deploy:
    image: docker:27-cli
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      HERO_TOKEN:
        from_secret: hero_token
    commands:
      - apk add --no-cache bash curl
      - curl -fsSL https://infra-heroes.de/install.sh | bash
      - ~/.local/bin/heroctl deploy --project my-project --yes
```

Building the image needs the Docker socket, so the repository has to be trusted in Woodpecker.
