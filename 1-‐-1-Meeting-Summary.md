# **Step 4: Copy Data to the Storage Account**

### 1. Authenticate with Azure using Device Code (from Git Bash)

    # Disable proxy for Azure Blob access if neededexport no_proxy=blob.core.windows.net # Set debugging flag (recommended for some corporate environments)export GODEBUG="x509negativeserial=1" # Log in to Azure using device code authentication./azcopy login --tenant-id=303eb4ae-b8cc-4179-a39c-cb4c266dd28e

You’ll be prompted with a **device code** and a **login URL** — typically:

    https://microsoft.com/devicelogin

Open that URL in your browser, enter the code displayed in your terminal, and sign in with your corporate Azure credentials.

Once complete, AzCopy will confirm:

    Login succeeded.

* * *

### 2. Verify Login Status

    ./azcopy login status

Expected output:

    INFO: You have successfully refreshed your token. Your login session is still active.

* * *

### 3. Create a Folder or Resource in the Blob Container

    ./azcopy make "https://testdumping.blob.core.windows.net/test/new-folder"

You should see:

    Successfully created the resource.

* * *

### 4. Upload, Download, and List Examples

#### 🔼 **Upload a Single File**

    ./azcopy copy "C:/Temp/testfile.txt" "https://testdumping.blob.core.windows.net/test/testfile.txt"

* * *

#### 📁 **Upload a Folder (Including All Subfolders and Files)**

    ./azcopy copy "C:/Temp" "https://testdumping.blob.core.windows.net/test" --recursive=true

This uploads all contents of `C:\Temp` — including subdirectories — to the `test` container.

* * *

#### 🔽 **Download All Files from the Container**

    ./azcopy copy "https://testdumping.blob.core.windows.net/test" "C:/Temp/Download" --recursive=true

This downloads all blobs from the container into your local `C:\Temp\Download` directory.

* * *

#### 📋 **List Files in the Container**

    ./azcopy list "https://testdumping.blob.core.windows.net/test"

* * *

# **Step 5: Authentication Troubleshooting**

If you encounter authentication errors such as:

    failed to obtain credential info: get cached token failed to ensure token fresh,DeviceCodeCredential can't acquire a token without user interaction.

Follow these steps:

1. Re-run the login command:

        ./azcopy login --tenant-id=303eb4ae-b8cc-4179-a39c-cb4c266dd28e

    You’ll again be prompted with a **device code** and the **[https://microsoft.com/devicelogin<svg width="20" height="20" viewbox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-\[0.75em\] w-\[0.75em\] stroke-current stroke-\[0.75\]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg>](https://microsoft.com/devicelogin)** URL.
2. If the issue persists, enable debugging:

        export GODEBUG="x509negativeserial=1"
3. Retry your login or copy command.

AzCopy will automatically handle device code authentication whenever a new token is needed.

* * *

### ✅ **Summary of Common Operations**

| Action | Command |
| --- | --- |
| Log in interactively | `./azcopy login --tenant-id=303eb4ae-b8cc-4179-a39c-cb4c266dd28e` |
| Check login status | `./azcopy login status` |
| Create folder in container | `./azcopy make "https://testdumping.blob.core.windows.net/test/new-folder"` |
| Upload single file | `./azcopy copy "C:/Temp/testfile.txt" "https://testdumping.blob.core.windows.net/test/testfile.txt"` |
| Upload folder recursively | `./azcopy copy "C:/Temp" "https://testdumping.blob.core.windows.net/test" --recursive=true` |
| Download folder recursively | `./azcopy copy "https://testdumping.blob.core.windows.net/test" "C:/Temp/Download" --recursive=true` |
| List container contents | `./azcopy list "https://testdumping.blob.core.windows.net/test"` |

* * *

Would you like me to make a **Markdown-formatted version** next (for Confluence, GitHub, or Azure DevOps wiki) — with headings, callouts, and syntax highlighting preserved?