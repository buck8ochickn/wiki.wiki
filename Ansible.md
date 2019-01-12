# Ansible



## Ansible notes 

## Ansible commands 

to run your play book 
```bash
#first you check the playbook
ansible-playbook -i hosts main.yml --check
#then you run the playbook
ansible-playbook -i hosts main.yml
#-i  [path to file containing lists of hosts]
# main.yml is your top level playbook file it contains your list of roles and names of the hosts to be used(these hosts must be in the hosts file indicated by -i)
 
```

