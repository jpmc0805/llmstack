# Security Policy

LLMStack is a personal, single-host deployment guide. It is designed to run
on a trusted machine, reachable only from that machine, with no outbound
network access during normal operation. It is not hardened for exposure to
a LAN or the internet, and the Ollama API it runs has no authentication of
its own.

If you find a security problem in this repository — for example a Compose
setting that exposes a service beyond the host, or a claim in the README
that the configuration does not actually enforce — please open a GitHub
issue describing it. Do not include real secrets, tokens, or `.env`
contents in the report.

Only the latest state of the default branch is maintained. Image versions
are pinned in `Ollama/docker-compose.yml`; check upstream Ollama and Open
WebUI advisories before deploying, and update the pins deliberately.
