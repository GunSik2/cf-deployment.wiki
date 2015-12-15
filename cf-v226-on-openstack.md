key generation
- jwt key
```
openssl genrsa -out privkey.pem 2048
openssl rsa -pubout -in privkey.pem -out pubkey.pem
```

cf deployment manifest generation
``` bash
./scripts/generate_deployment_manifest  openstack  cf-stub.yml cf-consul.yml > cf-deployment.yml
```

stub-cf.yml guide
- https://docs.cloudfoundry.org/deploying/openstack/cf-stub-openstack.html
- https://github.com/cloudfoundry/cf-release/tree/master/spec/fixtures/openstack
- consul key : http://docs.cloudfoundry.org/deploying/common/consul-security.html
- JWT key: https://github.com/cloudfoundry/uaa/blob/master/docs/Sysadmin-Guide.rst
- haproxy ssl pem: https://github.com/cloudfoundry/cf-release/tree/master/example_manifests
