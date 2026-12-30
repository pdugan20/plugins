# plugins

**This marketplace has moved to [pdugan20/skills](https://github.com/pdugan20/skills).** This repository is archived and
gets no more updates.

Plugin names haven't changed, but you need to remove the old marketplace before you add the new one.

## Claude Code

```text
/plugin marketplace remove patrick-plugins
/plugin marketplace add pdugan20/skills
/plugin install patrick-skills@patrick-plugins
/plugin install claudelint@patrick-plugins
```

## Codex

```bash
codex plugin marketplace remove patrick-plugins
codex plugin marketplace add pdugan20/skills
codex plugin add patrick-skills@patrick-plugins
codex plugin add claudelint@patrick-plugins
```

If you installed from an older marketplace named `pdugan20-plugins` or `patrick-tools`, remove that one too.

Past releases of `pdugan20/plugins` are listed in [CHANGELOG.md](CHANGELOG.md).
