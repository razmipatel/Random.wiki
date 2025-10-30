https://adb-1248664120956306.6.azuredatabricks.net/editor/notebooks/4218116081958925?o=1248664120956306#command/8978258414215082

Last execution failed
1
1
12
%fs
ls abfs://uc-metastore@saiddbrshducneu001.dfs.core.windows.net
UnknownRemoteException: Remote exception occurred:
	com.databricks.backend.daemon.data.server.FailedOperationAttemptException: Metadata operation failed
		at com.databricks.backend.daemon.data.server.DefaultMetadataManager.doReadFile$1(MetadataManager.scala:788)
		at com.databricks.backend.daemon.data.server.DefaultMetadataManager.$anonfun$readMountFile$16(MetadataManager.scala:844)