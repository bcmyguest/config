# Local Hindsight memory (ansible + personal-memory)

**personal-memory owns setup.** `./setup` uses a **Clack** UI (`wizard/`, like `npx skills`) to
pick the model backend first and query only that endpoint, then `scripts/wizard.sh` handles
Docker, LiteLLM routes (**`memory-reflect`**), secrets, and indexing. Per-machine defaults:
**`~/personal-memory/config/machine.env`** (from `machine.env.example`, gitignored). Needs Node
18+ for interactive setup; `./setup --yes` is bash-only.

Ansible only **clones** `~/personal-memory` and checks Docker. Run `./setup` by hand; the
role no longer calls `scripts/run-setup.sh` because the wizard hangs under ansible.

## Work laptop flow

```bash
ansible-playbook ~/.config/nvim/ansible/work.yml --tags hindsight   # clone + docker check

cd ~/personal-memory
cp config/machine.env.example config/machine.env
$EDITOR config/machine.env    # e.g. PM_BACKEND=custom, Meridian base URL, PM_REFLECT_MODEL
./setup                        # guided wizard
```

After the first run, `~/.config/hindsight/wizard.conf` remembers choices. Re-run `./setup` to
change backend or routes; edit **`~/.config/hindsight/litellm.yaml`** for a quick reflect-only
tweak, then `docker compose up -d litellm`.

## Agent hooks

`work.yml --tags agent-cli` wires the Hindsight coding-agent plugin (Cursor, Claude, Codex).
The wizard can install the plugin too (step 7); either path is fine.

## Reflect / Meridian

Reflect uses the **`memory-reflect`** alias in LiteLLM. The wizard asks for a **separate reflect
model** on lemond/ollama/custom backends. For [Meridian](https://github.com/rynfar/meridian), pick
**custom** backend, set base URL `http://host.docker.internal:3456/v1`, and choose a model from
Meridian’s `/v1/models` — Meridian must be running on the host.

Details: `~/personal-memory/README.md` (Model configuration).

## Verify

```bash
curl -fsS http://127.0.0.1:8888/health
```

Plugin reflect log: `~/.hindsight/coding-agents-logs/diag.jsonl`.
