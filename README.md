# Observability Logging

## Tags

### Permissions / Spaces

| Users              | Roles              | Space               | Data Views              | Settings              |
|--------------------|--------------------|---------------------|-------------------------|-----------------------|
| kibana-users-run   | kibana-roles-run   | kibana-spaces-run   | kibana-data-views-run   | kibana-settings-run   |
| kibana-users-debug | kibana-roles-debug | kibana-spaces-debug | kibana-data-views-debug | kibana-settings-debug |

### APM

| Agent Policies              | Integrations              |
|-----------------------------|---------------------------|
| kibana-agent-policies-run   | kibana-integrations-run   |
| kibana-agent-policies-debug | kibana-integrations-debug |

### Run all

| Name             |
|------------------|
| kibana-run-all   |
| kibana-debug-all |

---

```bash
ansible-playbook playbooks/general.yaml \
  --inventory inventories/hosts.yaml \
  --tags kibana-spaces-run
```


