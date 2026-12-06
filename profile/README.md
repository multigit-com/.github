# multigit.com — Multi-Forge Git & Planfile Ecosystem

> Jedna warstwa zadań **Planfile**, jedna powierzchnia kont i repozytoriów (**GitHub, GitLab, Gitea/Forgejo, Bitbucket, OneDev, lokalny/mesh Git**) oraz deterministyczna pętla agentów SDLC — bez uzależniania kodu od jednego dostawcy hostingu.

- 🌐 **Portal & Katalog Ekosystemu:** [https://multigit.com](https://multigit.com)
- 📋 **Plan migracji do `multigit-com`:** [MIGRATION-PLAN.md](https://multigit.com/docs/MIGRATION-PLAN.md)
- 🔐 **Auth & Sejf kluczy:** [AUTH-LOCKERLESS-SETUP.md](https://multigit.com/docs/AUTH-LOCKERLESS-SETUP.md)

## Główne filary

1. **Multi-Forge Workspace `[domain]/[org]/[project]`** — jednoznaczny układ katalogów (`github.com/multigit-com/www`, `gitlab.com/team/core`, `gitea.company.com/ops/infra`, `onedev.local/subactor/doctor-agent`) eliminujący kolizje nazw organizacji między platformami.
2. **Planfile Sync** — tickety i grafy DAG pozostają w repozytorium Git i są synchronizowane dwukierunkowo z GitHub, GitLab, Gitea, OneDev, Jira i Linear.
3. **PersonAuth SSO + Lockerless Leases** — logowanie OIDC + PKCE (`multigit.com`) i RFC 8628 Device Grant (`multigit` CLI) przez [`personauth.com`](https://personauth.com), połączone z krótkotrwałymi dzierżawami kluczy (`lease.issue`) oraz jednorazowymi linkami udostępniania (`share.open`) z [`lockerless.com`](https://lockerless.com).
4. **Deterministyczne Agenty SDLC** — rozdzielenie obserwacji (`probes-agent`, `trigger-agent`), kolejkowania (`queue-agent`, `ticket-radar`), diagnostyki (`doctor-agent`, `diagit`), realizacji (`coding-agent`, `repair-agent`, `resolve-agent`) i niezależnej walidacji exact-head (`validator-agent`).

## Główne repozytoria w `multigit-com` (10 skonsolidowanych projektów)

| Repozytorium | Rola | Języki | Link |
| :--- | :--- | :--- | :--- |
| **`www`** | Portal ekosystemu (`https://multigit.com`), logowanie PersonAuth (OIDC+PKCE), łączenie Lockerless (`share.open`) i konwerter `[domain]/[org]/[project]` | PHP, JS, HTML, CSS | [`multigit-com/www`](https://github.com/multigit-com/www) |
| **`python`** | CLI i SDK `multigit` (RFC 8628, dzierżawy 7 platform dla `planfile`, `share.open`, 5-platformowe `repos` i `workspace clone`/`migrate`) | Python | [`multigit-com/python`](https://github.com/multigit-com/python) |
| **`planfile-orchestration`** | Deterministyczna mechanika ticketów Planfile oddzielona od transportu i polityki kontrolera | JavaScript | [`multigit-com/planfile-orchestration`](https://github.com/multigit-com/planfile-orchestration) |
| **`meshsync`** | REST-owy synchronizator DVCS mesh dla rozproszonych repozytoriów Git i koordynator zadań | Python | [`multigit-com/meshsync`](https://github.com/multigit-com/meshsync) |
| **`probes-agent`** | Sondy obserwacyjne zamieniające anomalie repozytoriów w tickety Planfile i GitHub Issues | Python | [`multigit-com/probes-agent`](https://github.com/multigit-com/probes-agent) |
| **`resolve-agent`** | Fail-closed agent rozwiązujący konflikty merge w PR/MR z zachowaniem rozdziału aktorów | Python | [`multigit-com/resolve-agent`](https://github.com/multigit-com/resolve-agent) |
| **`willgit-fleet-rs`** | Zero-fork silnik Rust (`cdylib`/`stdio`) do inspekcji metadanych floty Git, worktree i dzierżaw | Rust, Python | [`multigit-com/willgit-fleet-rs`](https://github.com/multigit-com/willgit-fleet-rs) |
| **`repo2brief`** | Deterministyczny skaner workspace'u Git → JSON IR, DSL, Markdown, Mermaid i SVG dashboard | Python | [`multigit-com/repo2brief`](https://github.com/multigit-com/repo2brief) |
| **`multi-git`** | Zbiorcze operacje Git CLI na wielu lokalnych repozytoriach jednocześnie | JavaScript | [`multigit-com/multi-git`](https://github.com/multigit-com/multi-git) |
| **`gui`** | Panel webowy do podglądu, przenoszenia i zarządzania repozytoriami między organizacjami | JavaScript | [`multigit-com/gui`](https://github.com/multigit-com/gui) |

## Szybki start (`multigit` CLI)

```bash
pip install -e .
multigit auth login
printf '%s\n' 'https://lockerless.com/s#lk_shr_...' | multigit vault connect-share --stdin
multigit vault doctor
multigit workspace clone git@gitlab.com:team/core.git --root ~/repos
multigit workspace migrate --from-root ~/github --to-root ~/repos --org multigit-com   # dry-run (zabezpieczony przed worktree/lease)
multigit repos list --provider github --org multigit-com   # również: gitlab, gitea, bitbucket, onedev
multigit planfile --providers github,gitlab,onedev,gitea,bitbucket,jira -- sync onedev --direction from
```
