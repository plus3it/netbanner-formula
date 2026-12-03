# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This formula installs Microsoft NetBanner on Windows and sets the banner through registry values and group policy template files. The `netbanner` state installs the `netbanner` package from winrepo and copies the NetBanner `.admx` and `.adml` policy files into the Windows `PolicyDefinitions` directories. The `netbanner.custom` state includes `netbanner` and writes the banner settings (`CustomSettings`, `CustomBackgroundColor`, `CustomForeColor`, `CustomDisplayText`) to the NetBanner policy registry key. CI tests the formula on Windows runners (`windows-2019` and `windows-2022`).

### Formula-specific files

- `netbanner/map.jinja`: Holds the default values, the .NET requirement for each NetBanner version, and the `netbanner:lookup` pillar merge. It also reads the Windows registry and runs PowerShell on the minion to find the file paths.
- `netbanner/netbannerfiles/`: The `NetBanner.admx` and `NetBanner.adml` policy files that the `netbanner` state copies to the minion. The `admx_source` and `adml_source` settings point to them.
- `README.md`: Documents the pillar keys, the two states, and the requirement for a NetBanner package definition in winrepo. Microsoft does not distribute the package.

### Deviations from the salt-formula profile

- The `test.yml` matrix runs only the `netbanner` state, not `netbanner.custom`.
