NTP(Network Time Protocal)을 이용한 서버 시간 동기화를 수행한다.

### OpenStack Controller & Compute Node 설정 ###

- 설치 
``` bash
yum install ntp -y
```

- 방화벽
  - outbound udp, tcp 트래픽에 대한 123 포트 개방  

- 설정 Controller node)
``` bash
vi /etc/ntp.conf
server 127.127.1.0                   # ntp server
fudge 127.127.1.0 stratum 10         # ntp server

server kr.pool.ntp.org
server time.bora.net
server time.kornet.net
```
- 설정 (Compute node)
``` bash
vi /etc/ntp.conf
server 192.168.0.100 	      # Controlller internal ip 
```

- 실행
``` bash
service ntpd restart
```

- 점검
``` bash
[root@control01 ~]# ntpq -p
     remote           refid      st t when poll reach   delay   offset  jitter
==============================================================================
+send.mx.cdnetwo 131.107.13.100   2 u   14   64    1    1.203  -10.226   0.000
*time.bora.net   90.1.14.51       2 u   13   64    1    2.242  -48.389   0.000

[root@control01 ~]# date
2016. 01. 27. (수) 17:13:29 KST

[root@control01 ~]# ntpdate -d localhost
```

### OpenStack Instance (VM) 설정 ###
VM 인스턴스의 시간은 호스트 시간을 기준으로 로딩된다. 장기 운영되는 서비스는 별도 NTP 서버를 설정하여 운영 가능하다.

- 설정
```
sudo ln -sf /usr/share/zoneinfo/ROK  /etc/localtime
```

- 수동으로 NTP Server 기준 타임 셋팅
``` bash
/usr/sbin/ntpdate pool.ntp.org
```

### CF Instance 설정 ###
- 기 배포한 CF/Diego instance는 개별 서버로 들어가서 VM 설정과 동일한 작업을 수행 할 수 있다.
- APP 로그의 timezone은 Diego Cell VM 설정을 따르므로 위 작업을 마치면 자동으로 반영된다.
- bosh 배포 시 자동으로 반영하는 방법은 bosh errand를 이용한다

  
### Jenkins timezone 설정 ###
- 실행 스크립트에 timezone 설정을 추가함
``` bash
vi /etc/init.d/jenkins
    JAVA_ARGS="$JAVA_ARGS -Dorg.apache.commons.jelly.tags.fmt.timeZone=Asia/Seoul"  #추가 영역
    $SU -l $JENKINS_USER --shell=/bin/bash -c "$DAEMON $DAEMON_ARGS -- $JAVA $JAVA_ARGS -jar $JENKINS_WAR $JENKINS_ARGS" || return 2
```