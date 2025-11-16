# Observability Logging

## Tags

| Area               | Category          | Run                            | Debug                           |
|--------------------|-------------------|--------------------------------|---------------------------------|
| Kibana Core        | Spaces            | kibana-spaces-run              | kibana-spaces-debug             |
|                    | Data Views        | kibana-data-views-run          | kibana-data-views-debug         |
|                    | Settings          | kibana-settings-run            | kibana-settings-debug           |
| ------------------ | ----------------- | ------------------------------ | ------------------------------- |
| Identity           | Users             | kibana-users-run               | kibana-users-debug              |
|                    | Roles             | kibana-roles-run               | kibana-roles-debug              |
| ------------------ | ----------------- | ------------------------------ | ------------------------------- |
| Fleet              | Agent Policies    | kibana-agent-policies-run      | kibana-agent-policies-debug     |
|                    | Integrations      | kibana-integrations-run        | kibana-integrations-debug       |
|                    | Fleet Outputs     | kibana-fleet-outputs-run       | kibana-fleet-outputs-debug      |
| ------------------ | ----------------- | ------------------------------ | ------------------------------- |
| All                | All               | kibana-run-all                 | kibana-debug-all                |

---

```bash
ansible-playbook playbooks/general.yaml \
  --inventory inventories/hosts.yaml \
  --tags kibana-spaces-run
```


