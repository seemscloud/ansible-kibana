# Observability Logging

## Tags

### Permissions / Spaces

| Space               | Data Views              | Settings              |
|---------------------|-------------------------|-----------------------|
| kibana-spaces-run   | kibana-data-views-run   | kibana-settings-run   |
| kibana-spaces-debug | kibana-data-views-debug | kibana-settings-debug |

### Users

| Users              | Roles              |
|--------------------|--------------------|
| kibana-users-run   | kibana-roles-run   |
| kibana-users-debug | kibana-roles-debug |

### Fleet

| Agent Policies              | Integrations              | Fleet Outputs              |
|-----------------------------|---------------------------|----------------------------|
| kibana-agent-policies-run   | kibana-integrations-run   | kibana-fleet-outputs-run   |
| kibana-agent-policies-debug | kibana-integrations-debug | kibana-fleet-outputs-debug |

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


