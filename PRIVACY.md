# Privacy policy — Baskı Öncesi Kontrol

Updated:10December2026

**Publisher and privacy contact:** Duru Oguz — [duru.multishop@gmail.com](mailto:duru.multishop@gmail.com).

This policy describes the original `pod-print-qc` skills-only package and its public documentation. It does not describe the separate JavaScript or remotely hosted editions.

## Data processed by the packaged workflow

When you request a check, the scripts read the actual PNG, its metadata and any explicitly supplied selection masks available in the execution environment. They calculate pixel statistics, connected regions and SHA-256 file hashes. Reports can include filenames, image dimensions, color/alpha counts and region coordinates. Cleanup creates a separate image, diagnostic PNGs, before/after reports, CSV files and a changed-pixel mask. The source is opened for reading and retained unchanged.

## Processing and transmission

The bundled analysis and cleanup scripts contain no publisher HTTP endpoint, remote API connection or telemetry code. They do not automatically send images, outputs, file hashes or usage events to the publisher. There is no separate publisher-operated processing server or independent storage account in this package.

The scripts run in the execution environment made available by your ChatGPT/Work/Codex host. Host-managed processing can take place in the host's cloud. Uploading a file to ChatGPT or using host-provided generation, execution or connected tools remains subject to that provider's terms, privacy settings and policies. The package does not control platform logging or model-data settings, and does not claim that every file stays on your computer.

## Retention and deletion

The package writes outputs to the selected execution environment. It does not implement a retention timer, automatic24-hour deletion or a publisher file-deletion service. Access, persistence and removal of files and conversations depend on the host's actual controls and policies. Use those controls to manage the files held by that platform.

## Voluntary correspondence

Email is separate from the plugin's pixel-processing code. If you choose to email the publisher, the address, message and attachments you supply are transmitted through the email services involved; this is not an automatic collection performed by the plugin. Avoid sending sensitive or confidential material. For questions about correspondence handling or to request deletion of information you sent directly, contact the publisher at the address above. This policy does not promise a fixed mailbox-retention period or an automatic email-deletion schedule.

## Documentation hosting

These documents are hosted on GitHub. No custom analytics, contact form or image-upload handler is added by this documentation repository. GitHub may process requests and account data under its own [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). The plugin's publisher does not control GitHub's platform retention.

[Support](SUPPORT.md) · [Terms and use information](TERMS.md) · [Home](README.md)
