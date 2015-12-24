Install Vagrant 
```
wget https://releases.hashicorp.com/vagrant/1.8.0/vagrant_1.8.0_x86_64.deb
```
Install aws plugin
```
vagrant plugin install vagrant-aws 
```
Clone bosh-lite
```
sudo apt-get install git
git clone https://github.com/cloudfoundry/bosh-lite.git  
cd bosh-lite 
```
Create AWS Security Group
- Security Groups > Create Security Group > Create "bosh" security 
  - security name: bosh
  - security rule: allow port 22, 25555
- Key Pairs > Create key pair 
  - key pair name: bosh
```
mv ~/Downloads/bosh.pem ~/.ssh/bosh.pem  
chmod 600 ~/.ssh/bosh.pem  
```

Set environment variables
```
export BOSH_AWS_ACCESS_KEY_ID=<KEY>  
export BOSH_AWS_SECRET_ACCESS_KEY=<SECRET>  
export BOSH_LITE_KEYPAIR=bosh  
export BOSH_LITE_NAME=bosh-lite  
export BOSH_LITE_SECURITY_GROUP=sg-a4xxxxx 
export BOSH_LITE_PRIVATE_KEY=~/.ssh/bosh.pem  
```

Start up bosh-lite
```
vagrant up --provider=aws
```

Reference
- Vagrant Download http://www.vagrantup.com/downloads
- Bosh-lite AWS Provider https://github.com/cloudfoundry/bosh-lite/blob/master/docs/aws-provider.md
- bosh-lite can be better on AWS https://blog.starkandwayne.com/2014/11/12/bosh-lite-can-be-better-on-aws/
