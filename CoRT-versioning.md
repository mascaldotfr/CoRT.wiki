CoRT versioning is mostly targeted to people hosting CoRT on managed webhosting or without API.

## Format

`<last balance change game version>`-`<major>`.`<minor>` (eventually followed by `rcN` for release candidates)

## Rules

- If `<last balance change game version>` (new trainer dataset) or `<major>` (breaking change in CoRT) have changed, it requires a full update.
- If only `<minor>` changed, then you can eventually do changes manually or even discard them (bosses respawns, documentation etc.)
- If `<last balance change game version>` is changed, then `<major>`.`<minor>` start again from `1.0`

## Releases candidates

I would recommend to pick the 1st RC at least then wait for the final version. It's mostly destined to balance changes, since I always tend to forget something ;)

## Follow changes

- You can follow releases through CoRT's ATOM feed at https://github.com/mascaldotfr/CoRT/releases.atom
- On Unix-like system, if you have `jq` installed you can get the latest release through:
```shell
curl -s https://api.github.com/repos/mascaldotfr/CoRT/tags | jq '.[0].name'
```
- On Windows, open powershell instead and use this:
```powershell
Write-Host (Invoke-RestMethod -Uri "https://api.github.com/repos/mascaldotfr/CoRT/tags" -UseBasicParsing)[0].name
```
