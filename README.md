# Ansible Server Setup Automated with GitHub Actions

Configures multiple Ubuntu servers with Nginx and Docker using one Ansible playbook, triggered from GitHub Actions.

## Architecture

```
Push to main ─> GitHub Actions ─SSH─> Ansible Controller ─SSH (private network)─> node1, node2, node3
```

## Tech Stack

Ansible, Ansible Vault, GitHub Actions, Ubuntu, AWS EC2, Nginx, Docker

## Project Structure

```
.
├── .github/workflows/ansible.yml
├── group_vars/managed_nodes/vault.yml   # encrypted with Ansible Vault
├── inventory
└── playbook.yml
```

## What the Playbook Does

1. Updates the apt cache (valid for 1 hour).
2. Installs Nginx.
3. Installs Docker (`docker.io`).
4. Starts and enables Nginx.
5. Starts and enables Docker.

The tasks are idempotent, so running the playbook again changes only what is out of state.

## Inventory

Three hosts in the `managed_nodes` group, reached by the `ansible` user with privilege escalation. Replace the IP addresses with your own.

## Secrets

`vault.yml` holds `ansible_password`, encrypted with Ansible Vault.

```bash
ansible-vault edit group_vars/managed_nodes/vault.yml
```

| GitHub Secret | Purpose |
|---|---|
| `CONTROLLER_HOST` | Controller address |
| `CONTROLLER_USER` | SSH user |
| `CONTROLLER_PASSWORD` | SSH password |
| `ANSIBLE_VAULT_PASSWORD` | Vault password |

## Setup

1. Install Ansible and `sshpass` on the controller.
2. Create the `ansible` user with sudo rights on each node and allow SSH from the controller.
3. Clone this repository to `~/ansible-server-setup` on the controller.
4. Add the GitHub secrets.

## Run Manually

```bash
ansible managed_nodes -i inventory -m ping --ask-vault-pass
ansible-playbook -i inventory playbook.yml --ask-vault-pass
```

## CI/CD Flow

1. A push to `main` starts the workflow.
2. The runner connects to the controller over SSH.
3. The controller pulls the latest code.
4. It runs the playbook against all managed nodes.

## Future Improvements

- Use SSH keys instead of passwords.
- Keep host key checking enabled.
- Split the playbook into roles.
