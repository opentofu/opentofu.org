---
title: "On the HashiCorp CI credential leak"
slug: supply-chain-26-12-05
description: OpenTofu's maintainer team provides a statement on HashiCorp's credential leak announcement
---

On December 7th, 2026, [HashiCorp announced](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) a credential leak, potentially impacting the supply chain of their binaries and providers. We recommend reading their disclosure. In summary, while they haven't identified any compromised releases, we echo their precautions:

- Review activity logs for suspicious or unauthorized activity, including activity associated with the indicators of compromise listed below.
- Pin OpenTofu dependencies using dependency lock files to help prevent unintended changes to provider versions. Additional guidance is available in the [OpenTofu Dependency Lock File](https://opentofu.org/docs/language/files/dependency-lock/) documentation.
- Use official distribution channels when obtaining providers, including the OpenTofu Registry.
- Temporarily avoid automated upgrades of OpenTofu providers while HashiCorp completes their investigation.

As Maintainers of the OpenTofu project, we have also taken precautions to protect users:

- Ensured that no potentially impacted providers or modules (those in the `hashicorp` or `opentofu` namespace) have releases after the exploit date.
- Prevented any further updates to hashicorp providers or modules in our registry.
- Removed all inherited actions from our provider mirrors.
- Disabled updates to our mirrored providers.

To the last point: OpenTofu does not directly use HashiCorp's registry, but instead we maintain our own registry. We also have mirrors of `hashicorp`-namespaced providers, which we use to publish releases of these providers to the OpenTofu registry; these are not otherwise available in GitHub releases. No new versions of any potentially affected providers have been added to the OpenTofu registry, and existing providers have not been tampered with in the OpenTofu registry.

We will post an update when HashiCorp has completed their investigation; until then, we recommend taking this as a period of heightened vigilance.
