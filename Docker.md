Folgende Schritte sind Nötig um das Zeta Projekt auf den folgenden Servern lauffähig zu machen.
### Über SSH mit Server verbinden
* Development: http://zeta-dev.syslab.in.htwg-konstanz.de/
* Productive: http://zeta.syslab.in.htwg-konstanz.de/
* (Ask Admin for the Access data)

### prerequisites
* `apt-get update`
* `apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common`

### add docker repository and install
* `curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -`
* `add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/debian $(lsb_release -cs) stable"`
* `apt-get update`
* `apt-get install docker-ce docker-ce-cli containerd.io`

### install/copy docker-compose
* `curl -L "https://github.com/docker/compose/releases/download/1.24.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
* `chmod +x /usr/local/bin/docker-compose`

### checkout zeta repository
* `cd /opt/`
* `git clone https://github.com/Zeta-Project/zeta.git`

### start zeta
* `cd /opt/zeta/`
* `docker-compose up -d api`	#-d stands for detach, so run containers in background. But you have to wait some time till webapp is reachable although the starting in console is done.