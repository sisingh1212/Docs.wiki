### Create inventory
/etc/ansible/hosts  
* You can enter one server 
IP/FQDN
* You can create an alias
web ansible_host=IP/FQDN
* You can create a group
[webserver]
IP/FQDN
IP/FQDN

# Inventory parameters  
ansible_connection
ansible_port
ansible_user
ansible_ssh_pass 
# to ckeck all hosts are reachable:
ansible -m ping all

# Create any runbook with extension .yml and run
vi apache.yml
ansible-playbook apache.yml

