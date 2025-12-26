During the call, we discussed that it isn’t possible to create folders directly in the portal, as it uses the blob endpoint. However, we successfully worked around this by using the AzCopy command to create folders within the containers, accessing the blob endpoint rather than dfs.

Example command:

azcopy copy "c:\temp\copper\bronze" "https://sadnadpnpdneu001.blob.core.windows.net/dev" --recursive=true


As mentioned, could your storage team please confirm:

What the specific limitations are when creating folders within containers, and

The recommended method to create folders within a container.

I’d appreciate your confirmation and guidance on this.