ansible --list-hosts all

vi /etc/ansible/hosts

work/ansible

create dev file inside

[webserver]
web01
web02

[appserver]
app01
app02

[dbserver]
db01
db02

[control]
control

save file

Inside Ansible directory > ansible -i dev --list-hosts all

You will see above list

To avoid keeping on using -i need to create an ansible.cfg file in local directory

Because control host is local no need to run ssh for ansible.

issue > control ansible_connection=local






