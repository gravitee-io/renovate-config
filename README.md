# Gravitee-io - Renovate Config

Shared [renovate presets](https://docs.renovatebot.com/config-presets/) used by Gravitee.io repositories.

[Slab page](https://gravitee.slab.com/posts/renovate-keeping-up-to-date-gz65c5er)

## Defining presets

To define a `lib` presets, add a `lib.json` file to this repository.

```json
{
    "extends": ["config:base", "schedule:earlyMondays"],
    "prConcurrentLimit": 3,
    "rebaseWhen": "conflicted",
    "packageRules": [
        {
            "matchDatasources": ["orb"],
            "rangeStrategy": "replace"
        }
    ]
}
```

## Using presets

To reuse the lib preset just define your `.github/renovate.json` file as follows.

```json
{
  "extends": ["github>gravitee-io/renovate-config:lib"]
}
```

## Available presets

- `default`: Default preset for all Gravitee.io repositories.
- `lib`: Base preset for Gravitee.io library repositories.
- `plugin`: Base preset for any Gravitee.io plugin repositories (policy, reporter, endpoint, entrypoint...).
- <del>`policy`: Base preset for Gravitee.io policy repositories.</del> Use `plugin` instead
- <del>`reporter`: Base preset for Gravitee.io reporter repositories.</del> Use `plugin` instead
- `federationagent`: Base preset for Gravitee.io Federation Agent repositories.
- `gamma-module`: Base preset for Gravitee.io Gamma Module repositories.
- `automerge-patch`: Opt-in preset that lets Renovate merge patch updates by itself. See below.

## Automerge of patch updates

Add the preset after the base one:

```json
{
    "extends": ["github>gravitee-io/renovate-config", "github>gravitee-io/renovate-config:automerge-patch"]
}
```

- Only patch updates are merged. Renovate merges the pull request itself once every check is green. GitHub native auto-merge is turned off because it waits for the required review, even for an actor allowed to bypass it.
- Patch updates do not count towards the PR limits. Minor and major updates still do.
- Critical dependencies are excluded by the last rule of the preset. A repository that adds its own automerge rule must not re-enable them.
- Renovate only works on the default branch unless the repository sets `baseBranchPatterns`. A repository that also runs it on support branches decides for each of them in its own config, with a rule on `matchBaseBranches` that sets `automerge` to `false` where it is not wanted.
