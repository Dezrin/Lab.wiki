# Install Kubernetes (K8s) on Ubuntu 22.04

## Step 1 - Disable Swap
```sh
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```
## Configure Hostnames
```sh
sudo hostnamectl set-hostname "master-node"
```

## Update /etc/hosts
```sh
nano /etc/hosts
```

10.0.0.2 master-node  
10.0.0.3 worker-node1

## Set up the IPv4 bridge on all nodes
```sh
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# sysctl params required by setup, params persist across reboots
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system
```

## Install kubelet, kubeadm, and kubectl on each node

```sh
sudo apt-get update -y
sudo apt-get install -y apt-transport-https ca-certificates curl
sudo mkdir /etc/apt/keyrings
curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-archive-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update -y
sudo apt install -y kubelet=1.26.5-00 kubeadm=1.26.5-00 kubectl=1.26.5-00
```

## Install Docker
```sh 
sudo apt install docker.io -y
sudo mkdir /etc/containerd
sudo sh -c "containerd config default > /etc/containerd/config.toml"
sudo sed -i 's/ SystemdCgroup = false/ SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd.service
sudo systemctl restart kubelet.service
sudo systemctl enable kubelet.service
```

## Initialise the Kubernetes Cluster on the Master Node
```sh 
sudo kubeadm config images pull
```
Next, initialize your master node. The --pod-network-cidr flag is setting the IP address range for the pod network.

```sh
sudo kubeadm init --pod-network-cidr=10.10.0.0/16
```

To manage the cluster, you should configure kubectl on the master node. Create the .kube directory in your home folder and copy the cluster's admin configuration to your personal .kube directory. Next, change the ownership of the copied configuration file to give the user the permission to use the configuration file to interact with the cluster.

```sh
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## Configure kubectl and Calico
```sh 
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/tigera-operator.yaml
curl https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/custom-resources.yaml -O
```

Using the following command, modify the CIDR in the downloaded custom resources to match your pod network. Here, you're using the sed command to change the default CIDR value in the Calico custom resources to match the CIDR you used in the kubeadm init command.

```sh 
sed -i 's/cidr: 192\.168\.0\.0\/16/cidr: 10.10.0.0\/16/g' custom-resources.yaml
kubectl create -f custom-resources.yaml
```

## Add Worker nodes to the cluster
Once you have configured the master node, you can add worker nodes to the cluster. When initializing Kubeadm on the master node, you will receive a token that you can use to add worker nodes.

To add the worker nodes to the Kubernetes cluster, use the kubeadm join command. (It looks like this below command. You can get the variable values from the above steps)

```sh
sudo kubeadm join &lt;MASTER_NODE_IP>:&lt;API_SERVER_PORT> --token &lt;TOKEN> --discovery-token-ca-cert-hash &lt;CERTIFICATE_HASH>
```
## Verify the cluster and test
```sh
kubectl get nodes
```
<IMG  src="https://www.cherryservers.com/v3/assets/blog/2023-09-08/32.png"  alt="verify cluster"/>

If they are not presenting as ready, check the status of the Pods from your slave node

```sh
kubectl get pods -A
```
**If they present an error regarding localhost or 127.0.0.1, you need to export your Admin configuration on your Master Node from ``/etc/kubernetes/admin.conf`` and import it into the same location on your slave node.**
```sh
sudo cp /etc/kubernetes/admin.conf /home/<username>/admin.conf
sudo chmod 777 /home/<username>/admin.conf
sudo chown <username> /home/<username>/admin.conf
```
You can then export this file via SFTP and import it into the same location within your Slave Node, after which you can copy it to the ``/etc/kubernetes/`` directory.

You can restart the Kubernetes services at any time with

```sh
systemctl restart kubelet
```

You can restart pods with the following command:

```sh
kubectl get pod <pod_name_and_id> -n <namespace> -o yaml | kubectl replace --force -f -
```

If connecting to Portainer, ensure that you use the following ports, depending on connection method:
- Load Balancer: ``9001 ``
- Node Port: ``30778``