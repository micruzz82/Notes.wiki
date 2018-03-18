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

Because control host is local no need to run ssh for ansible.

issue > control ansible_connection=local

Inside Ansible directory > ansible -i dev --list-hosts all

You will see above list

To avoid keeping on using -i need to create an ansible.cfg file in local directory

[defaults]  
inventory = ./dev

ansible --list-hosts all

ansible --list-hosts "*"

ansible --list-hosts webserver

ansible --list-hosts db01

ansible --list-hosts "app0*"

ansible --list-hosts webserver:control or ansible --list-hosts webserver,control

ansible --list-hosts webserver[0] is first item in webservers

ansible --list-hosts \!control display all except control servers

more info ansible/intro_patterns

ping all hosts

ansible -m ping all [-m is using the module ping]

ansible -m command -a "hostname" all

module index more info

create directory playbooks
create new file hostname.yml

start with ---

indent 2 and start code

\---  
  \- hosts: all  
    tasks:  
      \- name: Get server hostname  
        command: hostname  

command is the module

to run the playbook

ansible-playbook playbooks/hostname.yml

handlers are like tasks except they are triggered actions. they are called on by notify only if there is a change in the state.

  \- name: ensure apache2 started  
    service: name=apache2 state=started enabled=yes  

  \- name: ensure mod_wsgi enabled  
    apache2_module: state=present name=wsgi  
    notify: restart apache2  

handlers:  
  \- name: restart apache2  
    service: name=apache2 state=restarted  

using items to look through objects.

tasks:  
  \- name: install web components  
    apt: name={{item}} state=present update_cache=yes  
    with_items:  
      \- apache2  
      \- libapache2-mod-wsgi  
      \- python-pip  
      \- python-virtualenv  

copy files remotely

in the ansible directory, create a new folder structure as  
demo -  
>> - app -  
>>>>- demo.py  
>>>>- demo.wsgi  
>>>>- requirements.txt                                                   
>> - demo.conf

\- name: copy demp app source  
   copy: src=demo/app/ dest=/var/www/demo mode=0755  
   notify: restart apache2

\- name: setup python virtualenv  
pip: requirements=/var/www/demo/requirements.txt virtualenv=/var/www/demo/.venv  
notify: restart apache2

\- name: de-activate default apache site  
  file: path=/etc/apache2/sites-enabled/000-deafult.conf state=absent

\- name: activate demo apache site  
 file: src=/etc/apache2/sites-available/demo.conf dest=/etc/apache2/sites-enabled/demo.conf state=link  
notify; restart apache2  


templates  
in the ansible directory, create a new folder  
nginx.conf.j2  
upstream demo{  
{% for server in groups.webserver %}  
  server {{ server }};
}

server {  
    listen 80;  

location / {  
proxy_pass http://demo;  
}  
}  

\- name: configure nginx site  
template: src=templates/nginx.conf.j2 dest=/etc/nginx/sites-available/demo mode=0644  
notify: restart nginx  

handlers:  
\-name: restart nginx  
 service: name=nginx state=restarted  

\- name: ensure mysql listening on all ports  
   lineinfile: dest=/etc/mysql/my.cnf regexp=^bind-address  
               line="bind-address = 0.0.0.0"  
 notify: restart mysql

mysql_db module  
mysql_user module  
wait_for module  

command: service nginx status  
wait_for: port=80 timeout=1  
wait_for: port=80 state=drained 
wait_for: port=80 state=stopped  
wait_for: port=80 state=started  
wait_for: port=80  


uri module  

hosts: control
tasks:
name: verify connectivity
uri: url:http://{{item}} return_content=yes  
with_items: groups.loadbalancer  
register: lb_index

register location to save content and created new variable lb_index

- fail: msg="Index failed to return content"
  when:"'Hello, from sunny' not in items.content"
  with_items: "{{lb_index.results }}"

- fail: msg="Index failed to return content"
  when:"'Hello, from sunny {{item.item}}' not in items.content"
  with_items: "{{lb_index.results }}"

roles

create new folder roles

to create a base template use ansible galaxy

ansible-galaxy init [folder]

tasks always use main.yml


still need to create normal yml file to execute the code under role.

\---
\- hosts: control  
   become: true  
   roles:  
     \- control [name of folder under roles]

if you have templates like nginx.conf.j2

create a templates folder insides the roles

and in the tasks main.yml, remove any previous location of the template as the template module will recognize it need to look into the templates folder.

same with files.

move any service states to the end of the files


site.yml  

\---
- include: control.yml  
- include: database.yml  
- include: webserver.yml  
- include: loadbalancer.yml  



