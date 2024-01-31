## Create a directory structure for Ansible in bash ##

Bash script to create an Ansible directory structure in linux. It will prompt you for a project_root name.  

```bash
#!/bin/bash

# Define the project root directory
project_root="USER INPUT"
read -p "Enter project directory: " project_root


# Create the project root directory
mkdir -p "$project_root"

# Create subdirectories
subdirectories=(
    "inventory/production"
    "inventory/staging"
    "group_vars"
    "host_vars"
    "roles/common/tasks"
    "roles/common/handlers"
    "roles/common/templates"
    "roles/common/vars"
    "roles/web_server/tasks"
    "roles/web_server/handlers"
    "roles/web_server/templates"
    "roles/web_server/vars"
    "roles/database/tasks"
    "roles/database/handlers"
    "roles/database/templates"
    "roles/database/vars"
    "playbooks"
)

for dir in "${subdirectories[@]}"; do
    mkdir -p "$project_root/$dir"
done

# Create files
touch "$project_root/inventory/production/hosts.ini"
touch "$project_root/inventory/staging/hosts.ini"
touch "$project_root/group_vars/all.yml"
touch "$project_root/group_vars/production.yml"
touch "$project_root/group_vars/staging.yml"
touch "$project_root/playbooks/deploy_app.yml"
touch "$project_root/playbooks/setup_environment.yml"
touch "$project_root/ansible.cfg"

# Display completion message
echo "Ansible directory structure created successfully in $project_root."

```