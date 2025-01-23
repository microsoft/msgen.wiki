The Microsoft Genomics team has created a method to continue to execute the original binary files used in the Microsoft Genomics service.

Here's a high-level summary of what the script does:

1. Setup and Initialization:
Defines variables (location, names, VM size, URLs, etc.).
Generates a secure random password for the virtual machine (VM).
Sets a cleanup function to delete the resource group if there's an error.
2. Azure Resource Management:
Checks if the identity resource group exists; creates it if not.
Checks if the main resource group exists; creates it if not.
Checks if the managed identity exists; creates it if not.
Assigns the Contributor role to the managed identity for the main resource group.
3. VM Creation:
Fetches the latest image for MicrosoftWindowsServer:WindowsServer:2022-datacenter-azure-edition.
Creates a virtual machine (VM) in Azure with the specified configuration, enabling features like secure boot and vTPM.
Assigns the managed identity to the VM.
4. Script Execution:
Constructs a PowerShell command (msgen.ps1) to run on the VM.
Installs and configures the Azure VM Custom Script Extension to execute the PowerShell script, passing in relevant input parameters.
Inside the PowerShell Script (msgen.ps1):
Environment Setup:

Creates necessary directories for processing, like inputs, outputs, logs, and references.
Downloads and installs the AzCopy utility to manage file transfers.
File Handling:

Downloads genomics reference files and other necessary resources.
Authenticates with Azure using the managed identity and downloads input files from the provided URLs.
Genomics Processing:

Downloads and extracts the msgen-oss toolset.
Runs the genomics tool to process the input files and generate output and logs.
Output Upload:

Uploads the generated output files to the specified Azure Blob Storage prefix.
Compresses and uploads log files for troubleshooting.
Resource Cleanup (if parameters provided):

Installs Azure CLI on the VM.
Authenticates with the managed identity to delete the VM's resource group, effectively cleaning up resources.
5. Completion and Cleanup:
Prints the completion status and highlights that the VM will delete itself after the process completes.
Key Functionality:
Resource Management: Handles Azure resource groups, VMs, and identities dynamically.
Automation: Automates genomics workflows using Azure resources and tools.
Cleanup: Ensures resource cleanup after task completion to avoid lingering costs.

Instructions:

1. Pre-create a user-assigned managed identity in a separate resource group, to re-use between executions.  Grant the identity the `Storage Blob Data Contributor` role on your storage account.
2. Clone this repository
3. Execute the `run-on-azure-vm.sh` script, replacing `<YOUR-STORAGE-ACCOUNT>` with your storage account name:

`./run-on-azure-vm.sh westus msgen2025 Standard_D64d_v5 msgen2025-vm msgen2025-identity msgen2025-uamidentity https://<YOUR-STORAGE-ACCOUNT>.blob.core.windows.net/inputs/1.fq.gz https://<YOUR-STORAGE-ACCOUNT>.blob.core.windows.net/inputs/2.fq.gz https://<YOUR-STORAGE-ACCOUNT>.blob.core.windows.net/outputs`

The arguments correspond to:
```bash
AZURE_LOCATION="${1:-westus}"
STEM_NAME="${2:-msgen2025}"
RESOURCE_GROUP="${3:-${STEM_NAME}-vm}"
IDENTITY_RESOURCE_GROUP="${4:-${STEM_NAME}-identity}"
IDENTITY_NAME="${5:-${STEM_NAME}-identity}"
VM_SIZE="${6:-Standard_D64d_v5}"
INPUT_URL1="${7}"
INPUT_URL2="${8}"
OUTPUT_URL_PREFIX="${9}"
```

Here’s a detailed explanation of all the arguments and their roles in the script:

AZURE_LOCATION (${1:-westus}):

Description: Specifies the Azure region/location where the resources will be created (e.g., westus, eastus, etc.).
Default Value: westus if not provided.
Purpose: Determines the geographic region for the Azure resources, which can impact performance and cost.
STEM_NAME (${2:-msgen2025}):

Description: A base name or "stem" used as a prefix for naming resources (e.g., VMs, resource groups, managed identities).
Default Value: msgen2025 if not provided.
Purpose: Ensures consistent and identifiable naming of all resources created by the script.
RESOURCE_GROUP (${3:-${STEM_NAME}-vm}):

Description: The name of the Azure resource group where the VM and associated resources will be created.
Default Value: ${STEM_NAME}-vm (e.g., msgen2025-vm).
Purpose: Groups all Azure resources (VM, networking, storage, etc.) into a logical container for easier management.
IDENTITY_RESOURCE_GROUP (${4:-${STEM_NAME}-identity}):

Description: The name of the Azure resource group where the managed identity is created.
Default Value: ${STEM_NAME}-identity (e.g., msgen2025-identity).
Purpose: Separates identity resources from other resources, potentially for organizational or security purposes.
IDENTITY_NAME (${5:-${STEM_NAME}-identity}):

Description: The name of the Azure managed identity to be created or used.
Default Value: ${STEM_NAME}-identity (e.g., msgen2025-identity).
Purpose: Provides the managed identity for authenticating the VM and performing operations like file transfers.
VM_SIZE (${6:-Standard_D64d_v5}):

Description: Specifies the size of the VM to be created (e.g., CPU cores, memory).
Default Value: Standard_D64d_v5, which is a high-performance VM with 64 vCPUs and significant memory.
Purpose: Allows customization of the VM's capacity based on workload requirements.
INPUT_URL1 (${7}):

Description: URL of the first input file to be downloaded and processed by the genomics workflow.
Default Value: None (mandatory argument).
Purpose: Provides the location of the primary input dataset.
INPUT_URL2 (${8}):

Description: URL of the second input file (optional).
Default Value: None (optional argument).
Purpose: Allows for a secondary input dataset to be downloaded and processed if available.
OUTPUT_URL_PREFIX (${9}):

Description: The URL prefix for uploading the output files generated by the workflow.
Default Value: None (mandatory argument).
Purpose: Specifies the destination where processed results will be stored (e.g., Azure Blob Storage).
Summary of Roles:
General Setup: AZURE_LOCATION, STEM_NAME, RESOURCE_GROUP, IDENTITY_RESOURCE_GROUP, IDENTITY_NAME, VM_SIZE.
Input/Output Workflow: INPUT_URL1, INPUT_URL2, OUTPUT_URL_PREFIX.