
Bosh-lite 소스 다운로드
``` bash
git clone https://github.com/cloudfoundry/bosh-lite
```

Bosh-lite VM 설치
``` bash
cd bosh-lite
vagrant up --provider=virtualbox
(필요시) vagrant box update
```

SSH 를 지원하는 클라이언트로 서버 접속
``` bash
vagrant ssh
ssh -p 2222 -i insecure_private_key  vagrant@127.0.0.1
ssh -p 2222 vagrant@127.0.0.1  (Default password: vagrant)
```

기반 패키지 설치
``` bash
sudo apt-get update
sudo apt-get install curl unzip git libmysqlclient-dev libpq-dev unzip -y
```

Go 설치
``` bash
wget https://storage.googleapis.com/golang/go1.4.2.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.4.2.linux-amd64.tar.gz
echo 'export GOROOT=/usr/local/go' >> ~/.bash_profile
echo 'export PATH=$PATH:$GOROOT/bin' >> ~/.bash_profile
```

Ruby 설치
``` bash
\curl -sSL https://rvm.io/mpapis.asc | gpg --import -
\curl -sSL https://get.rvm.io | bash -s stable --ignore-dotfiles 
echo 'source ~/.rvm/scripts/rvm' > ~/.bash_profile
. ~/.bash_profile
rvm install ruby-2.1.7
rvm rubygems current
gem install bundle --no-document
gem install rake
```

Bosh CLI 설치
``` bash
gem install bosh_cli --no-ri --no-rdoc
```

Bosh Stemcell 다운로드
- 웹브라우저에서 https://bosh.io/stemcells 로 접속 후 최신 warden-boshlite stemcell을 선정하여 다운로드 받음
- bosh-lite의 경우 cf v226 추천 stemcell 버전은 2776 (Openstack, AWS, Vmware의 경우 3147)  
``` bash
wget https://s3.amazonaws.com/bosh-warden-stemcells/bosh-stemcell-2776-warden-boshlite-ubuntu-trusty-go_agent.tgz
```

(AWS인 경우) bosh target 설정
```
bosh target <director_ip>
```

Bosh Stremcell 업로드
``` bash
bosh upload stemcell bosh-stemcell-2776-warden-boshlite-ubuntu-trusty-go_agent.tgz
```

CF 소스 다운로드 
```
mkdir ~/workspace; cd ~/workspace
git clone https://github.com/cloudfoundry/cf-release
cd ~/workspace/cf-release
git checkout v226
(개발 빌드 시) git checkout develop
(개발 빌드 시) ./scripts/update
```

Spiff 설치
``` bash
wget https://github.com/cloudfoundry-incubator/spiff/releases/download/v1.0.7/spiff_linux_amd64.zip
unzip spiff_linux_amd64.zip; rm -f spiff_linux_amd64.zip
sudo mv spiff /usr/local/bin
```

CF 설정 파일 생성
``` bash
cd ~/workspace/cf-release
./scripts/generate-bosh-lite-dev-manifest //에러 무시하고 한번 더 실행
./scripts/generate-bosh-lite-dev-manifest
```

(AWS인 경우) manifest domain 설정 변경
- cf.yml 파일을 열고, bosh-lite.com 값을 모두 <director-ip>.xip.io 로 변경

CF 배포
``` bash
cd ~/workspace/cf-release
(직접 빌드 시) bosh create release --force; 
bosh -n upload release releases/cf-226.yml
bosh -n deploy
```

CF 배포 확인
``` bash
bosh vms
```

CF CLI 설치
``` bash
wget "https://cli.run.pivotal.io/stable?release=linux64-binary&version=6.14.0&source=github-rel"
tar xvzf release=linux64-binary&version=6.14.0&source=github-rel
rm -f release=linux64-binary&version=6.14.0&source=github-rel
chmod +x cf
mv cf /usr/local/bin
```

CF 앱 배포 테스트
``` bash
mkdir -p test-php;  cd test-php
echo "<?php phpinfo(); ?>" > index.php
cf push test-php -b https://github.com/cloudfoundry/php-buildpack.git
```



참조
- cf install guide: https://docs.cloudfoundry.org/deploying/openstack/install_cf_openstack.html
- cli release: https://github.com/cloudfoundry/cli/releases

