create a nodes and update the host details in /etc/ansibe/hosts
[root@ip-172-31-95-223 ansible]# vi /etc/ansible/hosts
[nodeservers]
3.82.217.103 ansible_user=ec2-user ansible_connection=ssh ansible_ssh_private_key_file=/home/ec2-user/bcreddydevops1useast1.pem
44.211.194.63 ansible_user=ec2-user ansible_connection=ssh ansible_ssh_private_key_file=/home/ec2-user/bcreddydevops1useast1.pem

make sure you have 400 permission by default have 664 permissions

[root@ip-172-31-95-223 ansible]# ansible nodeservers -m ping
![image](https://user-images.githubusercontent.com/32007360/194709718-56819de4-5fcd-4e2f-80a1-6a552442a518.png)

to remove this waring we need to update the ansible.cnf 
interpreter_python = /usr/bin/python

[defaults]
interpreter_python = /usr/bin/python
host_key_checking = false
remote_user = ec2-user
ask_pass = false
private_key_file = /root/aws-ansible/bcreddydevops1useast1.pem
roles_path = /root/aws-ansible/roles
[privilege_escalation]
become = true
become_method = sudo
become_user = root
become_ask_pass = false
![image](https://user-images.githubusercontent.com/32007360/194709827-418b569a-e22e-4516-960a-cc12cc4e2d54.png)
after saving if you ping 
![image](https://user-images.githubusercontent.com/32007360/194709869-9b54fe27-0d31-41b8-95cb-7899ae27e062.png)
