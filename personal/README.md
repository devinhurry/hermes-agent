# Personal Feishu reaction context

The `personal` branch used to add the original bot message to Feishu reaction events.
Upstream moved Feishu out of Hermes core on 2026-11-29, deleting
`plugins/platforms/feishu/`. Keeping the modified adapter there caused the upstream
sync workflow's modify/delete conflict and would leave a nonfunctional adapter.

The customization now lives in the separate Feishu plugin:

- Repository: <https://github.com/devinhurry/hermes-official-plugins/tree/personal-feishu-reaction-context/feishu>
- Commit: `2af144bffccdeb4026e6df4bfa08ef34cedd506f`
- Based on the official catalog's plugin commit `5704038b05eb6ff476036b2eef03c02aed6a91c6`.

Reactions to this bot's messages carry up to 200 characters of the original text,
multilingual post or interactive card, normalized to one line:

```text
reaction:added:THUMBSUP ctx:Backup complete
```

Bot ownership and sender admission checks still apply. Missing or unreadable text
falls back to the bare reaction event. Message snippets are not written to INFO logs.

## Activate on a gateway

After updating Hermes to a version that has moved Feishu out of core, run these
commands on the machine and profile that runs the gateway:

```sh
hermes plugins install 'devinhurry/hermes-official-plugins#feishu' \
  --force --ref 2af144bffccdeb4026e6df4bfa08ef34cedd506f
hermes gateway restart
```

This replaces the official `feishu` plugin with the customized version; existing
Feishu credentials and settings remain in the same profile. The explicit commit
pin prevents unattended plugin updates from overwriting the customization. To
update it later, merge upstream into the plugin branch, test it, then reinstall
with the new full commit SHA.

The core catalog is kept unchanged so routine upstream catalog updates do not
create another merge conflict. Synchronizing this Git repository does not install
the plugin or restart any gateway; activation is a separate deployment step.

## Validation

- Core Feishu migration: 41 tests passed.
- Plugin reaction context and admission: 52 tests passed, including 15 new cases
  covering text, long messages, Chinese/English posts, cards, removal events,
  missing/unreadable bodies, unauthorized users and peer bots.
- Plugin manifest, isolated registration and security validation passed.
