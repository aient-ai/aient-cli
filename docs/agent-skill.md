# Agent skill

_Back to the [README](../README.md)_

Install the customer CLI workflow skill in the current agent project:

```sh
npx skills add aient-ai/aient-cli --skill use-aient-cli
```

Install it globally for Codex:

```sh
npx skills add aient-ai/aient-cli \
  --skill use-aient-cli \
  --agent codex \
  --global \
  --yes
```

The skill covers customer OAuth profiles, project selection, exact workspace
synchronization, retained execution recovery, and current public command
boundaries. Aient's own agents already have sandbox tools and should not create
nested CLI sandboxes.
