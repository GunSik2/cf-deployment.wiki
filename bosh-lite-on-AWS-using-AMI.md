Installation: EC2 api tool 
``` bash
sudo apt-get install ec2-api-tools
```

Create 
Instanicate from AMI
``` bash
ec2-run-instances ami-xxxxx -k ${EC2_KEYPAIR} -t <instance type>
```


Reference
- EC2 API Tool: https://help.ubuntu.com/community/EC2StartersGuide