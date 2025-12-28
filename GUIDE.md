# LAB GUIDE

VM SSH:

Master: ``` ssh -i ./master-node_key.pem azureuser@130.33.112.250 ```

Worker: ```ssh -i ./worker-node_key.pem azureuser@4.216.184.31 ```

## Table of Contents:
- [K8S INSTALLATION AND SETUP](#k8s-installation-and-setup)
- [HELM INSTALLATION AND SETUP](#helm-installation-and-setup)
- [ISTIO INSTALLATION AND SETUP](#istio-installation-and-setup)
- [JENKINS INSTALLATION AND SETUP](#jenkins-installation-and-setup)

- [SERVICE MESH](./SERVICE_MESH.md)
- [DEVSECOPS](./DEVSECOPS.md)

## K8S INSTALLATION AND SETUP

### Both nodes

Update the packages:

```bash
sudo apt update && sudo apt upgrade -y
```

Set hostname:

```bash
sudo hostnamectl set-hostname master    # On master
sudo hostnamectl set-hostname worker    # On worker
```

Edit the hosts file:

```bash
sudo vim /etc/hosts

<Master-IP> master
<Worker-IP> worker
```

Disable swap:

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

Load kernel modules:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Apply sysctl params:

```bash
sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables  = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system
```

Install and configure containerd:

```bash
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
```

Enable systemd cgroup driver:

```bash
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
sudo systemctl enable containerd
```

Install Kubernetes components:

```bash
sudo apt install -y apt-transport-https ca-certificates curl gpg

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo tee /etc/apt/trusted.gpg.d/kubernetes-apt-keyring.asc > /dev/null

echo 'deb [signed-by=/etc/apt/trusted.gpg.d/kubernetes-apt-keyring.asc] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

### Master Node

Initialize the Kubernetes control plane:

```bash
sudo kubeadm init --apiserver-advertise-address=<Master-IP> --pod-network-cidr=172.29.0.0/16
```

Set up kubeconfig for the azureuser:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Install Pod network add-on (Calico):

Download and apply the Calico manifest:
```bash
curl https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml -O
```

Edit the downloaded `calico.yaml` file to set the correct IP pool CIDR
Find the section that defines the IP pool (it should look like this):

```yaml
- name: CALICO_IPV4POOL_CIDR
  value: "172.29.0.0/16"
```
Then apply the manifest:
```bash
kubectl apply -f calico.yaml
```

### Worker Node
Join the worker node to the cluster (use the command outputted by the `kubeadm init` command on the master node):

```bash
sudo kubeadm join <Master-IP>:6443 --token <token> --discovery-token-ca-cert-hash sha256:<hash>
```

### Verification
On the master node, verify that all nodes are in Ready state:

```bash
kubectl get nodes
```

## HELM INSTALLATION AND SETUP

Source: [Helm Official Documentation](https://helm.sh/docs/intro/install/)

Install Helm:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
```

## ISTIO INSTALLATION AND SETUP

Source: [Istio Official Documentation](https://istio.io/latest/docs/setup/getting-started/)

Install Istio using Helm:

```bash
helm install istio-base istio/base -n istio-system --set defaultRevision=default --create-namespace
```

Install Istio Discovery:

```bash
helm install istiod istio/istiod -n istio-system --wait
```

Install Istio Ingress Gateway:

```bash
kubectl create namespace istio-ingress
helm install istio-ingress istio/gateway -n istio-ingress --wait
```

## JENKINS INSTALLATION AND SETUP

Source: [Jenkins Official Documentation](https://www.jenkins.io/doc/book/installing/kubernetes/#install-jenkins-with-helm-v3)

Configure Helm repository for Jenkins:

```bash
helm repo add jenkinsci https://charts.jenkins.io
helm repo update
```

Create directory on the host machine (worker node):

```bash
sudo mkdir -p /data/jenkins-volume/
sudo chown 1000:1000 /data/jenkins-volume/
```

Apply the configuration:

```bash
kubectl apply -f https://raw.githubusercontent.com/jenkins-infra/jenkins.io/master/content/doc/tutorials/kubernetes/installing-jenkins-on-kubernetes/jenkins-01-volume.yaml
```

Create service account:

```bash
kubectl apply -f https://raw.githubusercontent.com/jenkins-infra/jenkins.io/master/content/doc/tutorials/kubernetes/installing-jenkins-on-kubernetes/jenkins-02-sa.yaml
```

Paste the contents of https://raw.githubusercontent.com/jenkinsci/helm-charts/main/charts/jenkins/values.yaml into a file named `jenkins-values.yaml` and modify the following parameters:

- nodePort
```yaml
# -- k8s service type
serviceType: NodePort

nodePort: 32000
```

- storageClass under persistence to `jenkins-pv`

```yaml
storageClass: jenkins-pv # under persistence
```

- serviceAccount to use the created service account

```yaml
serviceAccount:
  create: false
# Service account name is autogenerated by default
name: jenkins
annotations: {}
```

Install Jenkins using Helm with the custom values file:

```bash
helm install jenkins -n jenkins -f jenkins-values.yaml jenkinsci/jenkins
```

Get your 'admin' user password by running:

```bash
jsonpath="{.data.jenkins-admin-password}"
secret=$(kubectl get secret -n jenkins jenkins -o jsonpath=$jsonpath)
echo $(echo $secret | base64 --decode)
```

Get the Jenkins service URL:

```bash
jsonpath="{.spec.ports[0].nodePort}"
NODE_PORT=$(kubectl get -n jenkins -o jsonpath=$jsonpath services jenkins)
jsonpath="{.items[0].status.addresses[0].address}"
NODE_IP=$(kubectl get nodes -n jenkins -o jsonpath=$jsonpath)
echo http://$NODE_IP:$NODE_PORT/login
```

Jenkins: http://4.216.184.31:32000/