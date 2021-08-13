# Active Directory

**Prerequisites**
- Must be executed from an internet-connected system to install module dependencies or required modules must be installed manually 
- For On-Prem Active Directory environments, StigRepo must be executed from a system with the Active Directory/RSAT Tools installed.
- Powershell Version 5.1 or greater

Execute the commands below to install the StigRepo Module, build the STIG repository, and generate STIG Checklists for On-Prem Active Directory environments:
1. Install-Module StigRepo
2. Initialize-StigRepo: # Builds the STIG Compliance Automation Repository and installs dependencies on the local system
3. New-SystemData:      # Scans the Active Directory Environment for targetted systems, determines applicable STIGs, and generates DSC configuration data
4. Start-DscBuild:      # Generates DSC Configuration scripts and MOF files for all DSC Nodes.
5. Sync-DscModules:     # Syncs DSC module dependencies across all DSC Nodes
6. Set-WinRMConfig:     # Expands MaxEnvelopSize on all DSC nodes
7. Get-StigChecklists:  # Generates STIG Checklists for all applicable STIGs for each DSC Node

Additional Commands:
- Start-DscConfiguration -Path "$StigRepoLocation\Artifacts\MOFs" # Enforces STIG configurations on all systems with generated MOF files. 
- Update-StigRepo # Updates dependent modules to and StigRepo to the latest versions available on the PoSH marketplace and updates STIG Data Files
