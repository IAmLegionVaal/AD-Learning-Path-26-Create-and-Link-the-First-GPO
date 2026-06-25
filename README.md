# AD Learning Path 26 — Create and Link the First GPO

## Objective
Create, configure, link, scope, test, and safely roll back a first Group Policy Object without using Default Domain Policy for unrelated workstation settings.

## Prerequisites
- Workstations OU with a test computer
- GPMC/RSAT
- Healthy SYSVOL
- Test client

## Setup
1. Create `GPO-Workstations-Baseline-Lab`.
2. Link it to `OU=Workstations`.
3. Configure a harmless test registry value.
4. Keep initial security filtering simple and documented.
5. Refresh policy on `CL01`, generate `gpresult`, and verify the registry result.
6. Test unlink and rollback behavior.

```powershell
$GpoName = 'GPO-Workstations-Baseline-Lab'
$Target = 'OU=Workstations,DC=corp,DC=lab'
if (-not (Get-GPO -Name $GpoName -ErrorAction SilentlyContinue)) {
    New-GPO -Name $GpoName -Comment 'Learning path first GPO'
}
New-GPLink -Name $GpoName -Target $Target -LinkEnabled Yes
Set-GPRegistryValue -Name $GpoName `
    -Key 'HKLM\Software\ADLearningPath' `
    -ValueName 'BaselineApplied' -Type String -Value 'True'
```

## Validation
```powershell
Get-GPO -Name 'GPO-Workstations-Baseline-Lab'
Get-GPInheritance 'OU=Workstations,DC=corp,DC=lab'
gpupdate.exe /force
gpresult.exe /scope computer /r
Get-ItemProperty 'HKLM:\Software\ADLearningPath'
```

## Evidence
Store GPO properties and ID, link/order, configured setting, `gpresult`, client result, rollback test, troubleshooting, and final pass/fail status under `evidence/`.

## Troubleshooting
- GPO denied: inspect security filtering and any WMI filter.
- GPO applies but setting is absent: confirm computer versus user configuration and registry path.
- Processing failure: validate DNS, SYSVOL, and the GroupPolicy Operational log.

## Security notes
Document each GPO's owner, purpose, scope, and rollback. Avoid broad untested WMI filters.

## Cleanup
Remove the link first, validate client rollback, then delete the GPO only when it has no other links.

## References
- Microsoft Learn: Group Policy processing
- Microsoft Learn: `New-GPO` and `New-GPLink`

## Next activity
`AD-Learning-Path-27-Configure-the-Domain-Password-Policy`
