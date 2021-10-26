# Getting Started with Azure Environments

This guide provides step-by-step guidance for configuring your Azure Environments.

### Command List
Below is a list of all of the commands provided within this guide to build and maintain your STIG Repository. For more more detailed explanations for each of these commands, run **Get-Help <My-Command> -Detailed**. 
- Install-Module -Name "StigRepo"
- Initialize-StigRepo
- New-AzSystemData
- Publish-AzAutomationModules
- Export-AzDscConfigurations
- Import-AzDscConfigurations
- Register-AzAutomationNodes


### Prerequisites
- Powershell session must be connected to an Azure Subscription (Connect-AzAccount)
- Azure Automation account must already exist within the subscription to leverage the StigRepo module

# Additional Resources

- [PowerSTIG Wiki](https://github.com/microsoft/PowerStig/wiki)
- [PowerSTIG Coverage Summary](https://github.com/Microsoft/PowerStig/wiki/StigCoverageSummary)