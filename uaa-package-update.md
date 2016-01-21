How to upgrade uaa package?

Several approaches
- update directly uaa vm 
- update director package
- create a new release & redeploy only the updated vm
- create a new release & redeploy the whole cf/diego 

Update directly uaa vm
- update uaa war file in uaa vm
  - uaa war is in "/var/vcap/packages/uaa/tomcat/webapps/ROOT.war"
  - create a temporary work directory and copy it, then unzip it (ROOT.war)
  - update or patch it (for example, WEB-INF/lib/cloudfoundry-identity-login-2.7.3.jar)
  - create a new zip and replace ROOT.war
- restart uaa
  - login as root and restart uaa 
``` bash
monit restart uaa
monit summary
```
