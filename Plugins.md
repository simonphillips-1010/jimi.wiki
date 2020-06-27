## Recommended Plugins

* remote - Automation for Linux and Windows using SSH, SCP, WINRM and SMB
* choice - Pause a jimiFlow and wait for user input
* event - SIEM like functionality
* occurrence - Alarm functionality for when thresholds are met, supports new, update and clear actions
* playbook - Run once capability and retry capability
* api - Run HTTP/S requests
* humio - Integration with humio event log management
* otx - Integration with alienVault Open Threat Exchange 
* dnstwister - Intergration with dnstwister

## Install

1. Coped downloaded plugin into the plugins directory within the root of jimi
```
mv plugin /opt/jimi/plugins/
``` 

2. Install any requirements
```
pip install -r requirements.txt
```

3. Restart jimi_core and jimi_web