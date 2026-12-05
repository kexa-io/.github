<p align="center">
  <a href="https://kexa.io/">
    <img src="/kexa-banniere-git.png"  alt="Kexa" />
  </a>
</p>

<h1 align="center" style="border-bottom: none">
    Open source compliance and security scanning
</h1>

<div align="center">

  ![kxn stars](https://img.shields.io/github/stars/kexa-io/kxn)
  ![Latest release](https://img.shields.io/github/v/release/kexa-io/kxn?sort=semver)
  ![Docker pulls](https://img.shields.io/docker/pulls/kexa/kxn)

</div>

<h6 align="center" style="border-bottom: none">
    One binary, no agent, 1,800+ rules for servers, databases, Kubernetes, cloud, SaaS and websites
</h6>

## Start here: [kxn](https://github.com/kexa-io/kxn)

kxn is the Kexa engine. It finds what is misconfigured or vulnerable in your
infrastructure, maps it to CIS, NIS2, SOC 2 and GDPR, and keeps watching.

```bash
curl -fsSL https://raw.githubusercontent.com/kexa-io/kxn/main/install.sh | sh
```

| Repository | What it is |
|---|---|
| [kxn](https://github.com/kexa-io/kxn) | The scanner: CLI, continuous monitoring, MCP server, Helm charts |
| [kxn-rules](https://github.com/kexa-io/kxn-rules) | Community compliance rules |
| [kxn-action](https://github.com/kexa-io/kxn-action) | GitHub Action to scan in CI |
| [kxn-agent](https://github.com/kexa-io/kxn-agent) | Autonomous compliance agent |
| [homebrew-tap](https://github.com/kexa-io/homebrew-tap) | `brew install kexa-io/tap/kxn` |

Kexa v2, the TypeScript version, is archived: [kexa-io/Kexa](https://github.com/kexa-io/Kexa) stays
available read-only. New projects should use kxn.
