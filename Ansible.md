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

# to ckeck all hosts are reachable:
ansible -m ping all

# Create any runbook with extension .yml and run
vi apache.yml
ansible-playbook apache.yml

