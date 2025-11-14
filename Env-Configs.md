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