Installation: EC2 api tool 
``` bash
sudo apt-get install ec2-api-tools
```


Create config file:  ~/.bashrc
```
export AWS_ACCESS_KEY=<Access Key>
export AWS_SECRET_KEY=<Secret Key>
```
- EC2_URL : 
  - US-East (Northern Virginia) : ec2.us-east-1.amazonaws.com
  - Asia Pacific (Tokyo) : ec2.ap-northeast-1.amazonaws.com

Validate config file
```
source ~/.bashrc
ec2-describe-regions
ec2-describe-images -o self -o amazon
```

Instanciate from AMI
``` bash
ec2-run-instances ami-xxxxx -k ${EC2_KEYPAIR} -t <instance type>
```


Reference
- Setting Up the Amazon EC2 Command Line Interface Tools http://docs.aws.amazon.com/AWSEC2/latest/CommandLineReference/set-up-ec2-cli-linux.html
- EC2 API Tool: https://help.ubuntu.com/community/EC2StartersGuide
- Getting Started with Amazon EC2: http://paulstamatiou.com/how-to-getting-started-with-amazon-ec2/