bosh ssh
```
bosh ssh --gateway_identity_file=~/.ssh/id_rsa_bosh  --gateway_host=AWS_IP --gateway_user=ubuntu --strict_host_key_checking=no
```
Reference
- cf/diego nat config :  http://bosh.io/docs/setup-aws.html
- cf security group : http://docs.cloudfoundry.org/deploying/openstack/security_group.html
- cf manifest stub : http://docs.cloudfoundry.org/deploying/aws/cf-stub.html
- bosh ssh : https://github.com/cloudfoundry/bosh-lite/blob/0d04591d0a6d2e80c56d6e10d9533d449875e232/docs/bosh-ssh.md