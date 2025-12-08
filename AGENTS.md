# Ansible Kibana Architecture & Logic

When working with this codebase, strictly adhere to the following idempotent synchronization pattern for all Kibana resources (Roles, Users, Spaces, Data Views, Fleet Outputs, etc.).

## Core Logic Flow

1. **Fetch Remote State (GET):**
   - Query the target Kibana API endpoint to list existing resources.
   - Map resources by their primary key (e.g., `id` or `name`).

2. **Load Local State (LOAD):**
   - Read the configuration from the `configs/` directory.
   - Parse the desired state for the specific resource type.

3. **Calculate Differences (SETUP):**
   - **CREATE:** If a resource exists in `Local Config` but NOT in `Remote API`.
   - **DELETE:** If a resource exists in `Remote API` but NOT in `Local Config` (Enforce strict consistency).
   - **UPDATE:** If a resource exists in BOTH. Update the API entity to match the local definition.

4. **Execution:**
   - Execute `create`, `update`, and `delete` tasks based on the calculated lists.
   - **Optimization:** Use Ansible `async` and `poll: 0` for bulk operations (Data Views, etc.) to improve performance.

## Directory Structure
- `configs/`: Contains the source of truth (YAML files).
- `roles/kibana/<role_name>/tasks/`: Contains the `get.yaml`, `load.yaml`, `setup.yaml`, `create.yaml`, `update.yaml`, and `delete.yaml` tasks implementing this logic.

