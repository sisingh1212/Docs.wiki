### Create inventory
/etc/ansible/hosts   
Example of host entry - vm1 ansible_host=hostmyvm1.hgtp.hfcbd.com ansible_user=root   

***

* You can enter one server 
IP/FQDN
* You can create an alias  
web ansible_host=IP/FQDN  
* You can create a group
[webserver]  
IP/FQDN  
IP/FQDN  

***

# Inventory parameters  
ansible_connection
ansible_port
ansible_user
ansible_ssh_pass 
***
### to ckeck all hosts are reachable:
ansible -m ping all

### Create any runbook with extension .yml and run
vi apache.yml
ansible-playbook apache.yml
ansible-playbook yaml_command.yml

***
[reference](http://www.mydailytutorials.com/introduction-shell-command-module-ansible/)
### Modules example:
- name: Executing a Command Using Shell Module 
  shell: ls -lrt > temp.txt  

- hosts: loc
  tasks:
  - name: Ansible Shell chdir and executable parameters 
    shell: ls -lrt > temp.txt 
    args:
      chdir: /root/ansible/shell_chdir_example 
      executable: /bin/bash

