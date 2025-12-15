<button class="flex min-w-0 shrink-1 items-center gap-0.5"><span class="font-medium w-full"><span class="flex items-center gap-1 truncate text-start align-middle text-token-text-secondary hover:text-token-text-primary dark:hover:text-token-text-primary dark:text-[var(--interactive-label-tertiary-default)]"><div class="truncate">Thought for 2m 32s</div></span></span></button>

## What to configure (based on the Hadoop ABFS doc + your values)

You need a **Hadoop `core-site.xml` ABFS OAuth client-credentials configuration**, scoped to your storage account (`sadbrdnadpprdneu001.dfs.core.windows.net`). Hadoop explicitly supports **per-account** ABFS settings using the `.<account>.dfs.core.windows.net` suffix. [hadoop.apache.org](https://hadoop.apache.org/docs/r3.3.6/hadoop-azure/abfs.html)

You also need to ensure the **`hadoop-azure`** module is on the runtime classpath (Hadoop calls this out via `HADOOP_OPTIONAL_TOOLS=hadoop-azure`). [hadoop.apache.org](https://hadoop.apache.org/docs/r3.3.6/hadoop-azure/abfs.html)

* * *

## Your ABFS URI (from your screenshot)

Use this in AB Initio / Hadoop paths:

    abfss://prod@sadbrdnadpprdneu001.dfs.core.windows.net/bronze

* * *

## `core-site.xml` (ONLY client secret left blank)

Paste the following into the `core-site.xml` that AB Initio will use (via `HADOOP_CONF_DIR` or whatever your admin uses), **leaving only the secret to fill**:

    <configuration> <!-- Use OAuth for this specific ADLS Gen2 (DFS) account --> <property> <name>fs.azure.account.auth.type.sadbrdnadpprdneu001.dfs.core.windows.net</name> <value>OAuth</value> </property> <!-- Client Credentials flow --> <property> <name>fs.azure.account.oauth.provider.type.sadbrdnadpprdneu001.dfs.core.windows.net</name> <value>org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider</value> </property> <!-- Entra ID (Azure AD) token endpoint (v1) --> <property> <name>fs.azure.account.oauth2.client.endpoint.sadbrdnadpprdneu001.dfs.core.windows.net</name> <value>https://login.microsoftonline.com/303eb4ae-b8cc-4179-a39c-cb4c266dd28e/oauth2/token</value> </property> <!-- App Registration (Client) ID --> <property> <name>fs.azure.account.oauth2.client.id.sadbrdnadpprdneu001.dfs.core.windows.net</name> <value>ef13d014-48b7-46ed-8af0-c27dc301bb83</value> </property> <!-- Client Secret (leave blank here and fill securely) --> <property> <name>fs.azure.account.oauth2.client.secret.sadbrdnadpprdneu001.dfs.core.windows.net</name> <value>__FILL_IN_CLIENT_SECRET__</value> </property> </configuration>

This matches Hadoop’s documented OAuth client credentials settings (`auth.type=OAuth`, `ClientCredsTokenProvider`, and the `oauth2.client.*` keys), and the concept of scoping them per storage account. [hadoop.apache.org+1](https://hadoop.apache.org/docs/r3.3.6/hadoop-azure/abfs.html)

* * *

## Runtime prerequisites your AB Initio admin should enforce

1. Ensure ABFS connector jars are available (Hadoop notes using the `hadoop-azure` module / optional tools): [hadoop.apache.org](https://hadoop.apache.org/docs/r3.3.6/hadoop-azure/abfs.html)

    - Common pattern:

            export HADOOP_OPTIONAL_TOOLS=hadoop-azure
2. No special “private endpoint” setting is needed in `core-site.xml`; it relies on **DNS resolving** `sadbrdnadpprdneu001.dfs.core.windows.net` to the **private endpoint IP**.

* * *

## Quick test (from the AB Initio host)

Once the config + jars are in place:

    hadoop fs -ls abfss://prod@sadbrdnadpprdneu001.dfs.core.windows.net/bronze

If you paste the exact error you get (401 vs 403 vs DNS/timeout), I’ll tell you precisely whether it’s token, RBAC/ACL, or private endpoint/DNS.






<configuration>

  <!-- Use OAuth for this specific ADLS Gen2 (DFS) account -->
  <property>
    <name>fs.azure.account.auth.type.sadbrdnadpprdneu001.dfs.core.windows.net</name>
    <value>OAuth</value>
  </property>

  <!-- Client Credentials flow -->
  <property>
    <name>fs.azure.account.oauth.provider.type.sadbrdnadpprdneu001.dfs.core.windows.net</name>
    <value>org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider</value>
  </property>

  <!-- Entra ID (Azure AD) token endpoint (v1) -->
  <property>
    <name>fs.azure.account.oauth2.client.endpoint.sadbrdnadpprdneu001.dfs.core.windows.net</name>
    <value>https://login.microsoftonline.com/303eb4ae-b8cc-4179-a39c-cb4c266dd28e/oauth2/token</value>
  </property>

  <!-- App Registration (Client) ID -->
  <property>
    <name>fs.azure.account.oauth2.client.id.sadbrdnadpprdneu001.dfs.core.windows.net</name>
    <value>ef13d014-48b7-46ed-8af0-c27dc301bb83</value>
  </property>

  <!-- Client Secret (leave blank here and fill securely) -->
  <property>
    <name>fs.azure.account.oauth2.client.secret.sadbrdnadpprdneu001.dfs.core.windows.net</name>
    <value>__FILL_IN_CLIENT_SECRET__</value>
  </property>

</configuration>
