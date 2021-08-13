# Getting Started with Active Directory Environments

This guide provides step-by-step guidance for configuring your Active Directory STIG Repository.

### Command List
Below is a list of all of the commands provided within this guide to build and maintain your STIG Repository. For more more detailed explanations for each of these commands, run **Get-Help <My-Command> -Detailed**. 
- Install-Module -Name "StigRepo"
- Initialize-StigRepo
- New-SystemData
- Start-DscBuild
- Set-WinRMConfig
- Sync-DscModules
- Get-StigChecklists
- Update-StigRepo

### Prerequisites
- Must be executed from an internet-connected system to install module dependencies or required modules must be installed manually 
- Local system must have Active Directory/RSAT Tools installed.
- Powershell Version 5.1 or greater
- Windows Remote Management (WinRM) connectivity/permissions to target systems 

## Step-By-Step Walkthrough

### Step 1: Install the StigRepo Module
Install the StigRepo module from the Powershell gallery onto the local system:
- Install-Module StigRepo

### Step 2: Build the STIG Repository
The commands provided below will establish your STIG repository by initializing the repository structure, identifying systems and which STIGs are applicable to them, and generating the artifacts that Desired State Configuration needs to configure/audit systems for STIG compliance. 

Initialize the STIG Repository and install DSC/PowerSTIG module dependencies by running the command below:
- Initialize-StigRepo -RootPath <Your\Repo\Path>

Scan the Active Directory Environment and identify target systems, determine applicable STIG requirements, and generate configuration data for each system that is identified. System data is stored in the *Systems* folder with a child folder created for each Organization Unit that is identified during the System Data build.
- New-SystemData

Generate compiled PowerSTIG Configurations/MOFs from System Data files. This command takes of the applicable STIG configuration and combines them into a single, customized STIG configuration for each system. 
- Start-DscBuild

### Step 3: Configure your target machines

Once your STIG Repository has been established locally, now it's time to prepare your target systems. The DSC/PowerSTIG modules must be synced across the environment and the WinRM MaxEnvelopeSize must be increased due to the size of the STIG configurations being larger than what is allowed by default. The commands below will sync the modules and winrm settings across all objects under the "Systems" folder. 

Configure/synchronize the WinRM MaxEnvelopeSize on all target systems
- Set-WinRMConfig

Configure/synchronize DSC/PowerSTIG modules across all target systems
- Sync-DscModules

### Step 4: Audit/Enforce STIG Compliance and generate STIG Checklists

Now that your target systems are configured and ready, we can start auditting and/or enforcing STIG Compliance. It is recommended to run "Get-StigChecklists" prior to enforcing compliance via DSC, as your systems may not be compliant with STIG requirements initially and enforcing them may break some services. Once the STIG Checklists are generated, you'll have a baseline for which settings will be modified on the target systems if/when STIGs are enforced.

Audit STIG compliance and generate STIG Checklists for all target systems
- Get-StigChecklists

Enforce STIG compliance across all target systems. This command is built-in to Desired State Configuration and is not specific to StigRepo.
- Start-DscConfiguration -Path "C:\StigRepository\Artifacts\Mofs" -Force

### Step 5: Maintain your STIG Repository

You'll need to ensure that your repository keeps up with DISA's quarterly STIG releases by updating the PowerSTIG module and it's dependencies. Running "Update-StigRepo" as new versions of PowerSTIG are released will ensure that your systems are fully up-to-date with the latest STIG requirements released by DISA.

Update PowerSTIG and dependent DSC modules to the latest version and generate new STIG data files. 
- Update-StigRepo

# Additional Resources

- [PowerSTIG Wiki](https://github.com/microsoft/PowerStig/wiki)
- [PowerSTIG Coverage Summary](https://github.com/Microsoft/PowerStig/wiki/StigCoverageSummary)