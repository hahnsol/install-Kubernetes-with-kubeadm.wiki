
## 기본설치
<pre>
<code>
sudo apt-get remove docker docker-engine docker.io containerd runc
sudo apt-get update

sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
</code>
</pre>

<br>
<br>

## Docker 설치
<pre>
<code>
>>> AMD버전
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

>>> ARM버전
sudo add-apt-repository \
   "deb [arch=arm64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

cat /etc/apt/sources.list | grep docker
</code>
</pre>

<br>
<br>

#### - 확인
<pre>
<code>
apt-cache policy docker-ce

systemctl enable docker
systemctl start docker
docker --version

systemctl status docker

sudo docker run hello-world
</code>
</pre>





