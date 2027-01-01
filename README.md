# Fatih Serdar Çakmak

Computer engineering student at Istanbul Technical University. I do security research and build open-source tools.

## Security research

| CVE | Project | Issue | CVSS 4.0 | Advisory |
|---|---|---|---|---|
| [CVE-2026-162448](https://www.cve.org/CVERecord?id=CVE-2026-162448) | hostapd | Authentication bypass via spoofed SAE commit and FT-SAE | 7.6 High | [GHSA-r949-46jw-cg2p](https://github.com/advisories/GHSA-r949-46jw-cg2p) |
| [CVE-2026-162676](https://www.cve.org/CVERecord?id=CVE-2026-162676) | hostapd | Heap buffer overflow via FT RIC response | 6.9 Medium | [GHSA-gpw7-r44v-6xq3](https://github.com/advisories/GHSA-gpw7-r44v-6xq3) |
| [CVE-2026-162675](https://www.cve.org/CVERecord?id=CVE-2026-162675) | wpa_supplicant | Type confusion in P2P2 PASN authentication | 6.0 Medium | [GHSA-jwrr-2r6c-r98q](https://github.com/advisories/GHSA-jwrr-2r6c-r98q) |
| [CVE-2026-162066](https://www.cve.org/CVERecord?id=CVE-2026-162066) | DjVuLibre | Format string in `DjVuFile::decode_chunk` | 6.9 Medium | [GHSA-qj4w-mgqq-rv4x](https://github.com/advisories/GHSA-qj4w-mgqq-rv4x) |
| [CVE-2026-162067](https://www.cve.org/CVERecord?id=CVE-2026-162067) | DjVuLibre | Format string in `DjVuMessageLite::InsertArg` | 6.9 Medium | [GHSA-3gh6-25gc-j8fw](https://github.com/advisories/GHSA-3gh6-25gc-j8fw) |

I fuzz C and C++ protocol and file-format parsers and send fixes upstream.
[Eleven of my commits](https://git.w1.fi/cgit/hostap/log/?qt=author&q=Fatih), including fuzz targets and fixes, are in hostap main.

## Projects

- [multi-model-orchestra](https://github.com/yatuk/multi-model-orchestra): routes coding work across Claude, GPT, Kimi and DeepSeek, with hard status gates and writes confined to git worktrees.
- [tamga](https://github.com/yatuk/tamga): self-hosted LLM security proxy that blocks, masks or routes personal data, secrets and prompt injection before they reach model APIs.
- [itu-mcp](https://github.com/yatuk/itu-mcp): MCP server that lets İTÜ students ask an AI assistant about their assignments, grades, attendance and schedule.
- [soc-n8n-workflows](https://github.com/yatuk/soc-n8n-workflows): ten import-ready n8n playbooks for alert triage, phishing analysis, IOC enrichment and CVE watch.
- [mcpradar](https://github.com/yatuk/mcpradar): security scanner for MCP servers that catches tool poisoning, prompt injection and supply-chain attacks.

[fscakmak.com](https://fscakmak.com) · [LinkedIn](https://linkedin.com/in/fatihserdar)
