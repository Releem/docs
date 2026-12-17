---
id: logs
slug: /installation/manage-the-releem-agent/logs
title: How to Check Releem Agent Logs?
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# How to Check Releem Agent Logs?

Choose the tab for the environment where the Releem Agent runs. Use the command or log location in that tab to inspect its logs.

Before you share log output, review it for sensitive values and customer data, and remove anything you should not disclose.

<Tabs queryString="platform">
  <TabItem value="debian" label="Debian" default>
    To check Releem Agent logs on Debian-based systems, use the following command:

    ```bash
    journalctl -u releem-agent
    ```

    This will show you all log entries related to Releem Agent in the system log.
  </TabItem>

  <TabItem value="centos" label="CentOS">
    To check Releem Agent logs on CentOS-based systems, use the following command:

    ```bash
    journalctl -u releem-agent
    ```

    This will display all log entries related to Releem Agent in the system messages log.
  </TabItem>

  <TabItem value="windows" label="Windows">
    In **Event Viewer**, open **Windows Logs → Application** and filter by the `releem-agent` event source. To read the 50 most recent Agent events from PowerShell, run the command below as Administrator.

    ```powershell
    Get-WinEvent -FilterHashtable @{ LogName = 'Application'; ProviderName = 'releem-agent' } -MaxEvents 50
    ```

    If you are troubleshooting an installation or update, check the log for the script you ran.

    - `C:\ProgramData\ReleemAgent\releem-install.log` records runs of `install.ps1`, including when it installs an update.
    - `C:\ProgramData\ReleemAgent\releem-mysqlconfigurer.log` records runs of `releem.ps1`, including its `-Update` mode.
  </TabItem>

  <TabItem value="aws-rds" label="AWS RDS">
    For AWS RDS installations, all Releem Agent logs are stored in CloudWatch under the `releem-agent` log group.

    To view the logs:
    1. Open the AWS Console
    2. Navigate to CloudWatch
    3. Go to Log groups
    4. Find and select the `releem-agent` log group
  </TabItem>

  <TabItem value="docker" label="Docker">
    To check Releem Agent logs when running in Docker, use the following command:

    ```bash
    docker logs [container_name]
    ```

    Note: By default, the container name is `releem-agent`. If you used a different name during container creation, replace `releem-agent` with your container name.
  </TabItem>
</Tabs>
