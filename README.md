# PPDS.Tools

> [!IMPORTANT]
> PPDS.Tools is retired. Published versions remain available to install from the [PowerShell Gallery](https://www.powershellgallery.com/packages/PPDS.Tools/) and no further versions are planned. Use the PPDS CLI. See the [migration guide](https://github.com/joshsmithxrm/power-platform-developer-suite/blob/main/website/docs/guides/migrate-from-ppds-tools.md) for command equivalents and the [PPDS issue tracker](https://github.com/joshsmithxrm/power-platform-developer-suite/issues) for support.

> [!CAUTION]
> CLI 1.4.2 and 1.4.3 read steps from `types` and ignore the `plugins` entries in a 1.1.0 `registrations.json`, so `ppds plugins clean` or `ppds plugins deploy --clean` can delete **every step of that assembly in Dataverse**.
>
> Before deploying, comparing or cleaning:
>
> 1. Save a copy of the old file.
> 2. Upgrade the plug-in project to PPDS.Plugins 3.0.0 or later and rebuild it. For an older build, these CLI versions report success and write an empty `types` list, which leads to the same deletion.
> 3. Run `ppds plugins extract --input <dll-or-nupkg> --output registrations.json --force`.
> 4. Check that each assembly lists the types and steps you expect under `types`, then reapply your hand edits.
>
> Unlike `Remove-DataverseOrphanedSteps`, both CLI cleanup commands run without confirmation, so preview either one with `--dry-run` first.

[![Build](https://github.com/joshsmithxrm/ppds-tools/actions/workflows/test.yml/badge.svg)](https://github.com/joshsmithxrm/ppds-tools/actions/workflows/test.yml)
[![PowerShell Gallery](https://img.shields.io/powershellgallery/v/PPDS.Tools.svg)](https://www.powershellgallery.com/packages/PPDS.Tools/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

PowerShell module for Dataverse plugin deployment and data migration. Part of the [Power Platform Developer Suite](https://github.com/joshsmithxrm/power-platform-developer-suite) ecosystem.

> **Note:** For CI/CD automation, consider using [ppds-alm](https://github.com/joshsmithxrm/ppds-alm) templates which use the CLI directly. The rest of this page is for people who still use the module.

## Installation

Stable **1.1.0** uses the native PowerShell implementation. Prerelease **1.2.0-alpha3** wraps the CLI and, when installing a missing CLI, does so without specifying a version. **1.4.1** is the only published CLI version the wrappers were tested with. Using 1.2.0-alpha3 with **CLI 2.0** is unsupported.

```powershell
# Install the PowerShell module
Install-Module PPDS.Tools -Scope CurrentUser -AllowPrerelease

# Install the CLI tool (required). Keep the version: CLI 2.0 is not supported.
dotnet tool install --global PPDS.Cli --version 1.4.3
```

**Requirements:**
- PowerShell 7.0+
- .NET 8.0+ SDK (for CLI tool)
- PPDS.Cli dotnet tool, version 1.4.x

The wrapper contracts are tested against the published **PPDS.Cli 1.4.1** package. For **1.4.2**, only offline extraction and schema analysis were checked, before it was published. Version **1.4.3** does not change the commands this module calls. The examples install 1.4.3 because it includes the security fixes from 1.4.2. Authentication and Dataverse operations are covered at the mock CLI boundary, without live-service validation. See [CLI compatibility and testing](docs/CLI_COMPATIBILITY.md).

---

## Cmdlets

| Cmdlet | Description |
|--------|-------------|
| **Authentication** | |
| `Connect-DataverseEnvironment` | Create authentication profile |
| `Get-DataverseProfile` | Get active profile |
| `Get-DataverseProfiles` | List all profiles |
| **Plugin Deployment** | |
| `Get-DataversePluginRegistrations` | Extract registrations from assemblies |
| `Deploy-DataversePlugins` | Deploy assemblies and register steps |
| `Get-DataversePluginDrift` | Detect configuration drift |
| `Remove-DataverseOrphanedSteps` | Clean up orphaned steps |
| `Get-DataversePlugins` | List registered plugins |
| **Data Migration** | |
| `Export-DataverseData` | Export data to ZIP file |
| `Import-DataverseData` | Import data from ZIP file |
| `Copy-DataverseData` | Copy data between environments |
| `Get-DataverseDependencyGraph` | Analyze schema dependencies |

---

## Quick Start

### 1. Create an Authentication Profile

```powershell
# Interactive login (device code)
Connect-DataverseEnvironment -DeviceCode -Name "dev" -Environment "https://myorg.crm.dynamics.com"

# Service principal (for CI/CD)
Connect-DataverseEnvironment `
    -Name "ci" `
    -ApplicationId $env:CLIENT_ID `
    -ClientSecret $env:CLIENT_SECRET `
    -TenantId $env:TENANT_ID `
    -Environment "https://myorg.crm.dynamics.com"
```

### 2. Deploy Plugins

```powershell
# Extract registrations from compiled assembly
Get-DataversePluginRegistrations -InputPath "./bin/Release/net462/MyPlugins.dll" -OutputPath "./registrations.json"

# Deploy to Dataverse (uses active profile)
Deploy-DataversePlugins -ConfigPath "./registrations.json"

# Or specify a profile
Deploy-DataversePlugins -ConfigPath "./registrations.json" -Profile "dev"

# Check for drift
Get-DataversePluginDrift -ConfigPath "./registrations.json"
```

### 3. Migrate Data

```powershell
# Export data
Export-DataverseData -SchemaPath "./schema.xml" -OutputPath "./data.zip"

# Import data
Import-DataverseData -DataPath "./data.zip" -BypassPlugins all

# Or copy directly between environments
Copy-DataverseData `
    -SourceEnvironment "dev" `
    -TargetEnvironment "test" `
    -SchemaPath "./schema.xml"
```

---

## Authentication

All cmdlets use profile-based authentication managed by the `ppds` CLI.

### Creating Profiles

```powershell
# Interactive (device code flow)
Connect-DataverseEnvironment -DeviceCode -Name "dev"

# Service principal with client secret
Connect-DataverseEnvironment `
    -Name "prod" `
    -ApplicationId "00000000-0000-0000-0000-000000000000" `
    -ClientSecret "your-secret" `
    -TenantId "00000000-0000-0000-0000-000000000000" `
    -Environment "https://org.crm.dynamics.com"

# Managed identity (Azure)
Connect-DataverseEnvironment -ManagedIdentity -Name "azure"

# GitHub Actions OIDC
Connect-DataverseEnvironment -GitHubFederated -ApplicationId $appId -TenantId $tenantId -Name "gh"
```

### Using Profiles

```powershell
# Use active profile (default)
Deploy-DataversePlugins -ConfigPath "./registrations.json"

# Specify profile
Deploy-DataversePlugins -ConfigPath "./registrations.json" -Profile "dev"

# Override environment
Export-DataverseData -SchemaPath "./schema.xml" -OutputPath "./data.zip" -Environment "https://test.crm.dynamics.com"
```

### Managing Profiles

```powershell
# List profiles
Get-DataverseProfiles

# Get active profile
Get-DataverseProfile

# Switch profile (use CLI directly)
ppds auth select --name dev

# Delete profile (use CLI directly)
ppds auth delete --name prod
```

---

## CI/CD Examples

> **Tip:** For production CI/CD, consider [ppds-alm](https://github.com/joshsmithxrm/ppds-alm) which provides reusable workflow templates using the CLI directly. The examples below are for existing pipelines that use PPDS.Tools.

### GitHub Actions

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write  # Required for OIDC
    steps:
      - uses: actions/checkout@v4

      - name: Setup
        run: |
          dotnet tool install --global PPDS.Cli --version 1.4.3
          Install-Module PPDS.Tools -Force -AllowPrerelease
        shell: pwsh

      - name: Authenticate
        run: |
          Connect-DataverseEnvironment `
            -GitHubFederated `
            -ApplicationId "${{ vars.AZURE_CLIENT_ID }}" `
            -TenantId "${{ vars.AZURE_TENANT_ID }}" `
            -Environment "${{ vars.DATAVERSE_URL }}" `
            -Name "deploy"
        shell: pwsh

      - name: Deploy Plugins
        run: |
          Deploy-DataversePlugins -ConfigPath "./registrations.json" -Profile "deploy"
        shell: pwsh
```

### Azure DevOps

```yaml
steps:
  - task: PowerShell@2
    inputs:
      targetType: inline
      script: |
        dotnet tool install --global PPDS.Cli --version 1.4.3
        Install-Module PPDS.Tools -Force -AllowPrerelease

        Connect-DataverseEnvironment `
          -ApplicationId "$(ClientId)" `
          -ClientSecret "$(ClientSecret)" `
          -TenantId "$(TenantId)" `
          -Environment "$(DataverseUrl)" `
          -Name "deploy"

        Deploy-DataversePlugins -ConfigPath "./registrations.json"
      pwsh: true
```

---

## Architecture

All cmdlets wrap the [`ppds`](https://github.com/joshsmithxrm/power-platform-developer-suite) CLI tool. This provides:

- **Single source of truth** - CLI is the implementation
- **Consistent behavior** - Same code path as CLI users

See [ADR-0001: CLI Wrapper Pattern](docs/adr/0001_CLI_WRAPPER_PATTERN.md) for details.

---

## Related Projects

| Project | Description |
|---------|-------------|
| [power-platform-developer-suite](https://github.com/joshsmithxrm/power-platform-developer-suite) | SDK + CLI + TUI + Extension + MCP |
| [ppds-alm](https://github.com/joshsmithxrm/ppds-alm) | CI/CD pipeline templates |
| [ppds-demo](https://github.com/joshsmithxrm/ppds-demo) | Reference implementation |
| [ppds-orchestration](https://github.com/joshsmithxrm/ppds-orchestration) | Parallel Claude Code sessions |

## License

MIT License - see [LICENSE](LICENSE) for details.
