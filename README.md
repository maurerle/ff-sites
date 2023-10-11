# ff-sites

Collection of Freifunk Gluon `site` repositories, one git submodule per community (`site-<community>`).
Each submodule is checked out on the branch with the most recent upstream commit (excluding `dependabot/*`, `issue/*`, `renovate/*`).

## Usage

```sh
git clone --recurse-submodules <this repo>
# or, in an existing clone:
git submodule update --init
```

Update all submodules to the latest commit of their latest branch:

```sh
git submodule foreach --quiet '
  git fetch -q origin
  b=$(git for-each-ref --sort=-committerdate --format="%(refname:short)" refs/remotes/origin \
      | grep "^origin/" | grep -Ev "^origin/(HEAD|dependabot|issue|renovate)" | head -1 | sed "s#^origin/##")
  git checkout -q -B "$b" "origin/$b"'
```

## Mirrors

If an upstream host is unreachable, point the submodule at a mirror:

```sh
git config -f .gitmodules submodule.<name>.url <mirror-url>
git submodule sync <name>
```

Currently `site-ffho` uses the GitHub mirror `FreifunkHochstift/ffho-site` instead of `git.ffho.net` (returns 403).

## Coverage

`Domains-data-*.csv` is a Grafana export of `gluon_domain_total` (nodes per community/domain). Every community in it should have its site repository here.

## Sites

List of all communities with their Gluon base, last commit and repository: [sites.csv](sites.csv).
