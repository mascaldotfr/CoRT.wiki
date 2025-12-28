CoRT versioning is mostly targeted to people hosting CoRT on managed webhosting or without API.

## Format

> [!NOTE]
> Early stable versions used a different numbering appending CoR last balance change version, but it appeared that's prone to errors so it changed.


It's semver with patch level used differently, as patch level is too granular for CoRT:

`<major>`.`<minor>`.`<patch>` (eventually followed by `-{rc,beta,alpha}.N` for release candidates, betas and alphas, or `+itemN` for stable versions with special addons for the official CoRT.)


## Rules

Depending on how good you are with fiddling with code, only major releases require a full upgrade.

| What changed | Should upgrade ? | Examples |
|---|---|---|
|`major`| Required if there is no `-rc.N` added | Balance update, breaking API change¹ |
|`minor`| Recommended | Monthly² updates with latest bug fixes and improvements |
|`patch`| **Immediatly** if not 0 | Quick hotfix for something that severely breaks site functionalities that can't wait the next minor update. Should never happen. |
|`-{rc,beta,alpha}.N`| Not recommended, excepted for `-rc.1` with a balance update (only ones to be put public) | Live tests, early balance updates |
|`+itemN`| Never | Updates for https://mascaldotfr.github.io/CoRT only |

### Foot notes

1. API breaks are unlikely to happen at this stage of development; if there is something *really* stable in CoRT that's this. Even when moving APIs around like I did before, I let a few weeks to people to upgrade, see [this](https://github.com/mascaldotfr/CoRT/issues/22) for example.
2. Monthly updates won't be monthly due to various reasons.

## Follow changes

- You can follow releases through CoRT's ATOM feed at https://github.com/mascaldotfr/CoRT/releases.atom
- On Unix-like system, if you have `jq` installed you can get the latest release through:
```shell
# Only stable releases
curl -s https://api.github.com/repos/mascaldotfr/CoRT/tags | jq -r 'map(select(.name | test("^(?!.*(?:alpha|beta|rc)).*$"; "i")))[0].name'

# All releases, including rc, beta and alpha
curl -s https://api.github.com/repos/mascaldotfr/CoRT/tags | jq '.[0].name'
```
- On Windows, open powershell instead and use this:
```powershell
# Only stable releases
$tags = Invoke-RestMethod -Uri "https://api.github.com/repos/mascaldotfr/CoRT/tags" -UseBasicParsing
$stableTag = $tags | Where-Object { $_.name -notmatch '(?i)(alpha|beta|rc)' } | Select-Object -First 1
Write-Host $stableTag.name

# All releases, including rc, beta and alpha
Write-Host (Invoke-RestMethod -Uri "https://api.github.com/repos/mascaldotfr/CoRT/tags" -UseBasicParsing)[0].name
```
