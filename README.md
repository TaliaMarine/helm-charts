# Helm Registry for Charts

This repository hosts Helm charts for various applications, making it easy to deploy them using Helm.

Mainly for personal use but feel free to use it as well and contribute!

MIT [LICENSE](LICENSE)

## Charts

- [NoteDiscovery](charts/note-discovery/README.md): A Helm chart for deploying the Note Discovery application.
- [Dovecot](charts/dovecot/README.md): Dovecot 2.4 IMAPS server with passwd-file users, cert-manager TLS and a mail PVC.
- [LinkWarden](charts/linkwarden/README.md): A Helm chart for deploying LinkWarden, a self-hosted password manager. Forked from https://github.com/fmjstudios/helm

## Mirrors

Charts here aren't all forks: [`mirror-home-assistant.yaml`](.github/workflows/mirror-home-assistant.yaml) re-publishes
[pajikos/home-assistant-helm-chart](https://github.com/pajikos/home-assistant-helm-chart)'s exact, unmodified releases to
`oci.tusca.be/home-assistant` on a daily schedule, since that chart's own GitHub Pages repo redirects every request
to a different host over plain HTTP, which a locked-down cluster app's egress policy may not allow.