# Working on this repo

Home Assistant blueprints and ESPHome device configs. **This repo is public.** Keep out of files, commit messages and pull requests:
passwords, keys, network addresses, sensor data, and anything about the house or the people who live in it.

## Changes

- One pull request per change, to `main`. The owner merges.
- Before pushing, run what CI runs:
  ```
  pip install yamllint pyyaml
  yamllint --strict .
  python .github/scripts/check_blueprints.py
  ```
- CI doesn't check Markdown. Look at the diff size before you commit: an edit script once grew the ESPHome README to 198,329 lines.
- Only Home Assistant config belongs here, no helper scripts.

## Blueprints (`blueprints/`)

- Each one needs `name`, `domain`, `input` and a `source_url` that points to its own file on `main`; CI checks this.
- Follow current Home Assistant syntax and best practices; look them up rather than relying on memory.

## ESPHome (`esphome/`)

- Prefer ESPHome with local control for new devices.
- Secrets go in `secrets.yaml` (git-ignored), with a placeholder in `secrets.yaml.example`. Prefix each one with the device name and
  two underscores (`projector__api_key`); only the Wi-Fi secrets are shared.
- Write instructions for the ESPHome add-on in Home Assistant, not for the command line.
- When a config's pins or steps change, update `esphome/README.md` in the same pull request.
