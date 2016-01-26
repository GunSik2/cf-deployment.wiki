Installation: EC2 api tool 
``` bash
sudo apt-get install ec2-api-tools
```


Create config file:  ~/.bashrc
```
export EC2_KEYPAIR=<your keypair name> # name only, not the file name
export EC2_URL=https://ec2.<your ec2 region>.amazonaws.com
export EC2_PRIVATE_KEY=$HOME/<where your private key is>/pk-XXXXXXXXXXXXXXXXXXXXXXXXXXXX.pem
export EC2_CERT=$HOME/<where your certificate is>/cert-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.pem
export JAVA_HOME=/usr/lib/jvm/java-6-openjdk/
```
- EC2_URL : 
  - US-East (Northern Virginia) : ec2.us-east-1.amazonaws.com
  - Asia Pacific (Tokyo) : ec2.ap-northeast-1.amazonaws.com

Validate config file
```
source ~/.bashrc
ec2-describe-images -o self -o amazon
```

Instanciate from AMI
``` bash
ec2-run-instances ami-xxxxx -k ${EC2_KEYPAIR} -t <instance type>
```


Reference
- EC2 API Tool: https://help.ubuntu.com/community/EC2StartersGuide
- Getting Started with Amazon EC2: http://paulstamatiou.com/how-to-getting-started-with-amazon-ec2/