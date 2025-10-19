`# Change your configs such as you need`
`ENV=development`

`# Database`
`DATABASE_URL=sqlite:///./cmdb.db`

`# Seller`
`CELERY_BROKER_URL=sqlalchemy+sqlite:///celery_broker.db`
`CELERY_RESULT_BACKEND=db+sqlite:///celery_results.db`

`# Jira Configuration`
`JIRA_URL=https://yourcompany.atlassian.net`
`JIRA_API_TOKEN=your_jira_api_token_here`
`JIRA_API_USER=your_email@company.com`
`JIRA_WORKSPACE_ID=your_workspace_id_here`
`JIRA_CLOUD_ID=your_cloud_id_here`

`# CMDB Configuration`
`CMDB_HOST=0.0.0.0`
`CMDB_PORT=8000`
`CMDB_USER=root`
`CMDB_INTERVAL_SECONDS=3600`
`CMDB_DEBUG=false`

`# Ansible Configuration`
`ANSIBLE_INVENTORY_PATH=inventories/default_inventory.ini`
`ANSIBLE_PLAYBOOK_PATH=playbooks/discovery.yml`
`ANSIBLE_TIMEOUT=300`

`# Logging`
`LOG_LEVEL=INFO`
`LOG_DIR=logs/`

`# Feature Toggles`
`ENABLE_PLUGINS=true`
`ENABLE_JIRA_SYNC=true`
`ENABLE_ANSIBLE_DISCOVERY=true`