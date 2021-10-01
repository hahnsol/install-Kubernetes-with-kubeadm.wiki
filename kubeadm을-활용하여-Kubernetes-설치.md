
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

<br>
<br>

## Kubernetes 설치
#### - 서명 키 추가
<pre>
<code>
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
</code>
</pre>

<br>
<br>

#### - Software Repositories 추가
<pre>
<code>
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF

sudo sysctl --system

sudo apt-get update && sudo apt-get install -y apt-transport-https curl

curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -

cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main

EOF

</code>
</pre>

<br>
<br>

#### - Kubernetes 설치 도구들
<pre>
<code>
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
</code>
</pre>

<br>
<br>

## Kubernetes 설정
#### - 각 서버에서 스왑 메모리를 비활성화하여 시작
<pre>
<code>
systemctl enable kubelet
systemctl daemon-reload
systemctl restart kubelet

swapoff -a

vi /etc/fstab >> swap에 해당하는 영역을 #으로 주석처리!!
</code>
</pre>

<br>
<br>

#### - 각 서버 노드에 고유한 호스트 이름 할당
<pre>
<code>
>> Master node
sudo hostnamectl set-hostname master

>> Worker node
sudo hostnamectl set-hostname worker1
</code>
</pre>

<br>
<br>

#### - 마스터 노드에서 Kubernetes 초기화
<pre>
<code>
# --apiserver-advertise-address = 노드의 IP
kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=10.0.10.21


mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
</code>
</pre>

<br>
<br>

#### - 클러스터에 pod 네트워크 배포
<pre>
<code>
# You should now deploy a pod network to the cluster.
# Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
#  https://kubernetes.io/docs/concepts/cluster-administration/addons/

sudo kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
</code>
</pre>

<br>
<br>

#### - woker node를 클러스터와 join
<pre>
<code>
# Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 10.0.10.21:6443 --token 0r4hhi.tsdtgzvcy0wtjbvv \
    --discovery-token-ca-cert-hash sha256:2385ad1bc116e6c232c016e42e4fba23100b9c3102d23403ffaf175070c64445
</code>
</pre>

<br>
<br>

## Kubernetes 잘 설치되었는지 확인
<pre>
<code>
# Master
$ kubectl get nodes
NAME      STATUS   ROLES    AGE    VERSION
master    Ready    master   6m4s   v1.19.1
worker1   Ready    <none>   55s    v1.19.1

$ kubectl get pods --all-namespaces
</code>
</pre>

<br>
<br>




