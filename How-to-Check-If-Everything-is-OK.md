
:hammer_and_wrench: **A work-in-progress** :hammer_and_wrench:

This doc assumes you know how to use the CLI. Using the CLI is the best way to troubleshoot (and to do everything Ziesha-Helper too). The [Quick Start Guide](Quick-Start-Guide.md) and [CLI Commands Reference](CLI-Commands-Reference.md) have useful info to get you familiar with the CLI.

## Where to Find Things
The file structure for Linux and macOS. 
```
/home/user
├─ .local/
│   └── bin/
│      ├─ ziesha
│   └── ziesha/
│      ├─ ziesha-helper/
│      │      ├─ AUTHOR
│      │      ├─ VERSION
│      │      ├─ ziesha-common.sh
│      │      ├─ ziesha-helper.sh
│      │      ├─ ziesha-service.sh
│      │      ├─ ziesha-summary.sh
│      │      ├─ ziesha-usage.sh
│      ├─ bazuka/
│      │      └─ (Source files ...)
│      ├─ uzi-miner/
│      │      └─ (Source files ...)
│      ├─ uzi-pool/
│      │      └─ (Source files ...)
│      ├─ zoro/
│      │      └─ (Source files ...)
│      ├─ zoro-dat/
│      │      └─ (Data fles for zoro ...)
├─ .bazuka/
│      └─ (and more...)
├─ .bazuka.yaml
└─ .bazuka-wallet
```

### Linux & macOS
* Bazuka config: `~/.bazuka.yaml`


# CLI

You can use the CLI command `ziesha set --network NETWORK_NAME` to set your network name. Be sure to restart bazuka after making settings changes.

## Config File

In `.bazuka.yaml` you can set the level of detail for your bazuka. 

```yaml
---
listen: "0.0.0.0:8765"
external: "123.123.123.123:8765"
network: NETWORK_NAME
miner_token: ErehR29ZopBdHKlKk5LOjT54rT4Osl
bootstrap:
  - "1.2.3.4:8765"
  - "11.22.33.44:8765"
  - "111.222.333.444:8765"
db: /home/user/.bazuka
```
