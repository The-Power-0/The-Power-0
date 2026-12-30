# Software family licensing policy

The Power and 8PM maintain a family of independently licensed projects. The license in each repository, together with its upstream terms and applicable component notices, governs that project. This policy is a maintenance guide; it is not a blanket license grant, does not amend an upstream license, and does not assert rights owned by third parties.

## Defaults for new work

- **GPL-3.0-only** for new standalone applications and game-mod software where the contributors have authority to grant it. Distributed covered derivatives must satisfy the GPL's source and notice requirements.
- **Apache-2.0** for new independent reusable libraries, protocols and interoperability components where permissive reuse is desirable.
- Preserve existing MIT, Apache, GPL and custom licenses. Do not relicense someone else's contributions merely because a project is forked or rebranded. Do not combine incompatible code in a single derivative work without resolving permissions.
- Licenses apply to copyrightable material within contributors' rights. Third-party game content, branding, media and separately licensed components remain outside any blanket grant. See [TRADEMARKS.md](TRADEMARKS.md).

## Current project policy

| Repository | Applicable license / status | Provenance |
| --- | --- | --- |
| [PowerPlay](https://github.com/The-Power-0/PowerPlay) | GPL version 3; preserve existing terms | Plezy; retain upstream notices |
| [PowerLink](https://github.com/The-Power-0/PowerLink) | GPL version 3; preserve existing terms | Independent companion integration |
| [PowerCast](https://github.com/The-Power-0/PowerCast) | GPL version 3; preserve existing terms | FirePlay, UxPlay and other components |
| [PowerLauncher](https://github.com/The-Power-0/PowerLauncher) | GPL version 3; preserve existing terms | Arc Launcher / LTvLauncher / FLauncher |
| [PowerBackdrop](https://github.com/The-Power-0/PowerBackdrop) | Apache-2.0 | Independent integration |
| [PowerBackdrop Plugin](https://github.com/The-Power-0/PowerBackdrop-Plugin) | Apache-2.0 | Projectivy-compatible upstream API; retain NOTICE |
| [PowerMix](https://github.com/The-Power-0/PowerMix) | MIT for project-owned source | Virtual Cables, USB/IP-Win2 and other components retain their separate terms |
| [PowerArena](https://github.com/The-Power-0/PowerArena) | GPL-3.0-only for copyrightable original software contributions | Independent CS2 interoperability project; review artwork and media rights separately |
| [8PM Party Golf](https://github.com/The-Power-0/8PM-Party-Golf) | GPL-3.0-only for copyrightable original software contributions | Game-specific patch; no grant of game rights |
| [8PM SMBR2](https://github.com/The-Power-0/8PM-SMBR2) | GPL-3.0-only for copyrightable original software contributions | Game-specific patch; no grant of game rights |
| [OdysseyTogether](https://github.com/The-Power-0/OdysseyLocalCoop) | GPL-2.0-only | Odyssey Local Co-op and ExLaunch; retain existing notices |
| [HomeVision](https://github.com/The-Power-0/HomeVision) | Inherited custom BSD-derived terms; not standard BSD-3-Clause | DataVision and older TV Bro; retain original LICENSE.md and GUI attribution |
| [PowerForge](https://github.com/The-Power-0/PowerForge) | **Permission unresolved; no new grant** | AeroForge; hold new distribution pending clarification |
| [Jackbox Megapicker Patcher](https://github.com/The-Power-0/jackbox_megapicker_patcher) | **Permission unresolved; no new grant** | Stefanuk12 upstream; hold new distribution pending clarification |
| [HACS default fork](https://github.com/The-Power-0/default) | MIT | HACS upstream; preserve upstream copyright |

## Release checklist

1. Confirm rights and the relevant license for all inherited code, vendored sources, dependencies, and artwork before distribution.
2. Retain the full project license, copyright statements, required notices, and attribution. Record known third-party provenance in THIRD_PARTY_NOTICES.md and asset provenance where relevant.
3. For GPL binaries, make the complete corresponding source, including build and installation scripts as applicable, available by a compliant method; identify the exact source commit and include the license and applicable notices with each binary distribution. Do not treat a successful build as proof of compliance.
4. Review actual APKs, installers, ZIPs and runtime dependencies. Do not bundle proprietary game executables, firmware, keys, or unlicensed assets/media. Use independently obtained user content only with appropriate rights.
5. Preserve official release tags and previously granted licenses. New releases must meet the current policy; historical artifacts may require separate compliance review.
6. Escalate unresolved provenance or redistribution questions before publishing. Public GitHub visibility alone does not grant general redistribution rights.

The inventory is a repository-level policy and does not certify every transitive dependency, asset or release. For an unresolved project, obtain documented permission covering the inherited code and intended distribution or remove/reimplement material you cannot lawfully distribute before approving a release.
