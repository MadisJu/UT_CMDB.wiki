# Example .env file placed in the /src/core/configs folder
```
# Environment Configuration
ENV=development

# Database Configuration
DATABASE_URL=sqlite:///./cmdb.db

# Celery Configuration (using SQLite as broker)
# Celery Configuration
CELERY_BROKER_URL=sqlalchemy+sqlite:///celery_broker.db
CELERY_RESULT_BACKEND=db+sqlite:///celery_results.db


# Jira Configuration (optional - set these if you have Jira integration)
JIRA_URL=
JIRA_API_TOKEN=
JIRA_USER_EMAIL=
JIRA_ASSET_WORKSPACE_ID=
JIRA_CLOUD_ID=

# Ansible Configuration
ANSIBLE_INVENTORY_PATH=inventories/default_inventory.ini
ANSIBLE_PLAYBOOK_PATH=playbooks/discovery.yml
ANSIBLE_TIMEOUT=300

# Scheduler Configuration
DISCOVERY_INTERVAL_HOURS=24
SYNC_INTERVAL_MINUTES=60

# Logging Configuration
LOG_LEVEL=INFO

# Feature Toggles
ENABLE_PLUGINS=true
ENABLE_JIRA_SYNC=true
ENABLE_ANSIBLE_DISCOVERY=true

# CMDB Specific Settings
CMDB_HOST=0.0.0.0
CMDB_USER= root
CMDB_INTERVAL_SECONDS=3600
```

# Example of the jira_field_map.json file these will be generated automatically
```
{

    "server.hostname": "173",
    "server.os": "174",
    "server.os_version": "196",
    "server.model": "175",
    "server.mac_address": "176",
    "server.ipv4_address": "177",
    "server.ipv6_address": "178",
    "server.cpu_cores": "179",
    "server.processor_type": "180",
    "server.processor_count": "181",
    "server.memory_mb": "182",
    "server.swap_total_mb": "183",
    "server.disk_total_gb": "184",
    "server.tags": "185",

    "linux.distro": "186",
    "linux.kernel_version": "187",
    "linux.package_count": "188",

    "windows.os_version": "189",
    "windows.installed_updates": "190",

    "sparc.solaris_version": "191",
    "sparc.cpu_arch": "192",

    "application.app_name": "ATTR_ID_HERE",
    "application.version": "ATTR_ID_HERE",
    "application.dependencies": "ATTR_ID_HERE",

    "server.type": "193",
    "server.source": "194",
    "server.name": "100"
}

```