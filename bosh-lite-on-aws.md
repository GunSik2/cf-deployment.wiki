Install Vagrant 
```
wget https://releases.hashicorp.com/vagrant/1.8.0/vagrant_1.8.0_x86_64.deb
sudo dpkg -i vagrant_1.8.0_x86_64.deb
```
Install aws plugin
```
vagrant plugin install vagrant-aws 
```
Clone bosh-lite
```
sudo apt-get install git -y
git clone https://github.com/cloudfoundry/bosh-lite.git  
cd bosh-lite 
```
Create AWS Security Group
- Security Groups > Create Security Group > Create "bosh" security 
  - security name: bosh-lite
  - security rule: allow port 22, 25555, 80, 443, 8443
- Key Pairs > Create key pair 
  - key pair name: bosh-lite
```
mv ~/Downloads/bosh.pem ~/.ssh/bosh-lite.pem  
chmod 600 ~/.ssh/bosh-lite.pem  
```

Set environment variables
```
export BOSH_AWS_ACCESS_KEY_ID=<KEY>  
export BOSH_AWS_SECRET_ACCESS_KEY=<SECRET>  
export BOSH_LITE_KEYPAIR=bosh-lite  
export BOSH_LITE_NAME=bosh-lite  
export BOSH_LITE_SECURITY_GROUP=bosh-lite
export BOSH_LITE_PRIVATE_KEY=~/.ssh/bosh-lite.pem  
```

Configure bosh-lite
```
vi Vagrantfile  // add region info(Default us-east-1) 
v.region = 'us-west-1'
```

Start up bosh-lite
```
vagrant up --provider=aws
```

To check ssh
```
vagrant ssh-config
```

To secure bosh-lite password, after installing & targeting bosh-lite
```
bosh create user director
  Enter new password: **************
  Verify new password: **************
bosh login director
  Enter password:
  Logged in as `director'
bosh -n delete user admin
  User `admin' has been deleted
```

Reference
- Vagrant Download http://www.vagrantup.com/downloads
- Bosh-lite AWS Provider https://github.com/cloudfoundry/bosh-lite/blob/master/docs/aws-provider.md
- bosh-lite can be better on AWS https://blog.starkandwayne.com/2014/11/12/bosh-lite-can-be-better-on-aws/
- Deploying Cloud Foundry (CF) to Bosh-Lite on AWS https://blog.starkandwayne.com/2015/11/24/deploying-cf-onto-aws-using-bosh-lite-on-aws/
- Deploying BOSH Lite in a Subnet-Accessible Manner https://blog.pivotal.io/labs/labs/deploying-bosh-lite-subnet-accessible-manner
