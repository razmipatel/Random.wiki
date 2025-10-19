# Step 4: Copy Data to the Storage Account
 
## 1. Authenticate with Azure using Device Code (from Git Bash)
 
<![if !supportLists]>·         <![endif]># Disable proxy for Azure Blob access if needed  
 export no\_proxy=blob.core.windows.net  
   
 # Set debugging flag (recommended for corporate environments)  
 export GODEBUG="x509negativeserial=1"  
   
 # Log in to Azure using device code authentication  
 ./azcopy login --tenant-id=303eb4ae-b8cc-4179-a39c-cb4c266dd28e
 
You’ll be prompted with a device code and a login URL — typically https://microsoft.com/devicelogin. Open that URL in your browser, enter the displayed code, and sign in with your corporate Azure credentials. Once complete, AzCopy confirms: “Login succeeded.”
 
## 2. Verify Login Status
 
<![if !supportLists]>·         <![endif]>./azcopy login status
 
Expected output:  
 INFO: You have successfully refreshed your token. Your login session is still active.
 
## 3. Create a Folder or Resource in the Blob Container
 
<![if !supportLists]>·         <![endif]>./azcopy make "https://testdumping.blob.core.windows.net/test/new-folder"
 
Expected output: Successfully created the resource.
 
## 4. Upload, Download, and List Examples
 
<![if !supportLists]>·         <![endif]>Upload a Single File:
 
./azcopy copy "C:/Temp/testfile.txt" "https://testdumping.blob.core.windows.net/test/testfile.txt"
 
<![if !supportLists]>·         <![endif]>Upload a Folder (Including All Subfolders and Files):
 
./azcopy copy "C:/Temp" "https://testdumping.blob.core.windows.net/test" --recursive=true
 
<![if !supportLists]>·         <![endif]>Download All Files from the Container:
 
./azcopy copy "https://testdumping.blob.core.windows.net/test" "C:/Temp/Download" --recursive=true
 
<![if !supportLists]>·         <![endif]>List Files in the Container:
 
./azcopy list "https://testdumping.blob.core.windows.net/test"
 
# Step 5: Authentication Troubleshooting
 
If you encounter authentication errors such as:  
   
 failed to obtain credential info: get cached token failed to ensure token fresh,  
 DeviceCodeCredential can't acquire a token without user interaction.  
 <![if !supportLineBreakNewLine]>  
 <![endif]>
 
<![if !supportLists]>1.       <![endif]>1. Re-run the login command:
 
./azcopy login --tenant-id=303eb4ae-b8cc-4179-a39c-cb4c266dd28e
 
<![if !supportLists]>2.       <![endif]>2. If the issue persists, enable debugging:
 
export GODEBUG="x509negativeserial=1"
 
<![if !supportLists]>3.       <![endif]>3. Retry your login or copy command.
 
AzCopy automatically initiates the device code authentication process again whenever a new token is required.
 
## Summary of Common Operations

| Action | Command |
| --- | --- |
| Log in interactively | ./azcopy login --tenant-id=303eb4ae-b8cc-4179-a39c-cb4c266dd28e |
| Check login status | ./azcopy login status |
| Create folder in container | ./azcopy make "https://testdumping.blob.core.windows.net/test/new-folder" |
| Upload single file | ./azcopy copy "C:/Temp/testfile.txt" "https://testdumping.blob.core.windows.net/test/testfile.txt" |
| Upload folder recursively | ./azcopy copy "C:/Temp" "https://testdumping.blob.core.windows.net/test" --recursive=true |
| Download folder recursively | ./azcopy copy "https://testdumping.blob.core.windows.net/test" "C:/Temp/Download" --recursive=true |
| List container contents | ./azcopy list "https://testdumping.blob.core.windows.net/test" |