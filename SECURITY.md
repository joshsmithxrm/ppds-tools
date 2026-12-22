# Security Policy

## Supported Versions

PPDS.Tools is retired. No further versions are planned, so do not rely on security updates for any version of the module, 1.x included. Use the [PPDS CLI](https://github.com/joshsmithxrm/power-platform-developer-suite) instead. The [migration guide](https://github.com/joshsmithxrm/power-platform-developer-suite/blob/develop/website/docs/guides/migrate-from-ppds-tools.md) lists the matching commands.

---

## Reporting a Vulnerability

Do not open a public issue. Report the problem privately in the main PPDS repository, for the module as well as the CLI: [report a vulnerability](https://github.com/joshsmithxrm/power-platform-developer-suite/security/advisories/new). If it concerns the module, say so and name the version and the cmdlets.

---

## Known Security Considerations

### 1. PowerShell History

Commands appear in PowerShell history. Avoid passing secrets directly:

```powershell
# ❌ Bad - Secret in history
Connect-DataverseEnvironment -ClientSecret "my-secret" ...

# ✅ Good - Secret from environment
Connect-DataverseEnvironment -ClientSecret $env:CLIENT_SECRET ...
```

### 2. Script Execution Policy

PowerShell's execution policy affects module loading:

```powershell
# Check current policy
Get-ExecutionPolicy

# Set for current user (recommended)
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### 3. Module Source Verification

Verify you're installing from PowerShell Gallery:

```powershell
# Check module source
Find-Module PPDS.Tools | Select-Object Name, Version, Repository

# Install from official source only
Install-Module PPDS.Tools -Repository PSGallery
```
