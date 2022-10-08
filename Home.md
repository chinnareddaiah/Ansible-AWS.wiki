Welcome to the Ansible-AWS wiki!
https://medium.com/swlh/configuring-web-server-on-ec2-instance-using-ansible-in-one-click-83139c4cc55e

sudo amazon-linux-extras install ansible2 -y
yum install python2-pip -y
pip install boto3
pip show boto3
vi ec2create.yml

aws configure
chmod 400 key.pem

ansible-playbook ec2create.yml --syntax-check
ansible-playbook ec2create.yml

ansible-playbook ec2.yml --ask-vault-pass