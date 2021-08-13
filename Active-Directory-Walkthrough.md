# Getting Started with Active Directory

**Prerequisites**

- Must be executed from an internet-connected system to install module dependencies or required modules must be installed manually 
- For On-Prem Active Directory environments, StigRepo must be executed from a system with the Active Directory/RSAT Tools installed.
- Powershell Version 5.1 or greater

### Step 1: Install the StigRepo Module

Initialize the STIG Repository and install dependencies on the local system by running the following command:
- Install-Module StigRepo

### Step 2: Build your STIG Repository

Scan the Active Directory Environment to identify systems, determines applicable STIGs, and generate System Data
- New-SystemData

Generate compiled PowerSTIG Configurations/MOFs from System Data files
- Start-DscBuild

### Step 3: Configure your target machines

Configure/synchronize the WinRM MaxEnvelopeSize on all target systems
- Set-WinRMConfig

Configure/synchronize DSC/PowerSTIG modules across all target systems
- Sync-DscModules

### Step 4: Audit/Enforce STIG Compliance and generate STIG Checklists

Audit STIG compliance and generate STIG Checklists for all target systems
- Get-StigChecklists

Enforce STIG compliance across all target systems
Start-DscConfiguration -Path "C:\StigRepository\Artifacts\Mofs" -Force

### Step 5: Maintain your STIG Repository

Update PowerSTIG and dependent DSC modules to the latest version and generate new STIG data files. 
Update-StigRepo

### Additional Commands:
- Start-DscConfiguration -Path "$StigRepoLocation\Artifacts\MOFs" # Enforces STIG configurations on all systems with generated MOF files. 
- Update-StigRepo # Updates dependent modules to and StigRepo to the latest versions available on the PoSH marketplace and updates STIG Data Files
