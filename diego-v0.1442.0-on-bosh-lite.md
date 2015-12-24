
가정사항
- cf v226 on bosh-lite 설치 완료

Diego 소스 다운로드 
``` bash
cd ~/workspace
git clone https://github.com/cloudfoundry-incubator/diego-release
cd diego-release
git checkout v0.1442.0
(개발 빌드 시) git checkout develop
(개발 빌드 시) ./scripts/update
```

Diego 배포 설정 작성
``` bash
cd ~/workspace/diego-release
./scripts/generate-bosh-lite-manifests
```

Diego 배포
``` bash
bosh upload release https://bosh.io/d/github.com/cloudfoundry-incubator/garden-linux-release?v=0.328.0
bosh upload release https://bosh.io/d/github.com/cloudfoundry-incubator/etcd-release?v=18
cd ~/workspace/diego-release
bosh -n upload release releases/diego-0.1442.0.yml
(직접 빌드 시) bosh create release --force; bosh -n upload release
scripts/generate-bosh-lite-manifests
bosh deployment bosh-lite/deployments/diego.yml
bosh -n deploy
```

Diego 앱 배포 테스트
- 웹브라우저에서 접속 확인: http://test-php.bosh-lite.io
- 웹 접속이 되지 않는 경우 라우팅 등록: route add 10.244.0.0/24 192.168.50.4
``` bash
cf install-plugin Diego-Enabler -r CF-Community
cf enable-feature-flag diego_docker
cf push test-php --no-start -b https://github.com/cloudfoundry/php-buildpack.git
cf enable-diego test-php
cf start test-php
```

Diego Docker 앱 배포 테스트
- 웹브라우저에서 접속 확인: http://lattice-app.bosh-lite.io
``` bash
cf push docker-app -o cloudfoundry/lattice-app
```

참고: Diego window enable
``` bash
cd ~/workspace/cf-release
./scripts/generate-bosh-lite-dev-manifest \
    ~/workspace/diego-release/stubs-for-cf-release/enable_diego_windows_in_cc.yml 
```

참고
- ssh_proxy certificate : https://github.com/cloudfoundry-incubator/diego-design-notes/blob/master/ssh-access-and-policy.md
