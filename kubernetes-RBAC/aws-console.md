### TO INSTALL AWS EKS on AWS CONSOLE STEPS

## Create a ec2 instance and update it

# ========================
##copy all in this stage and paste

# install eksctl

curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin

eksctl version
# ==================================
##copy all in this stage and paste

# install aws cli
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" 
sudo apt install unzip 
unzip awscliv2.zip 
sudo ./aws/install

#check the version

aws --version
# ==========================
## Check if not exist the install kubectl on linux used the link below.

https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-kubectl-binary-with-curl-on-linux

# ===========================
##copy all in this stage and paste


#give permissions to kubectl

chmod +x kubectl

#Move the kubectl into the usr/local/bin
$mv kubectl /usr/local/bin

#verfy the installation of kubectl

$kubectl version
# ============================
##copy all in this stage and paste


curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

kubectl version
# ===========================
## configure the aws cli with access key and secret key id

aws configure

# ==========================
##copy all in this stage and paste

eksctl create cluster --name eks-cluster-204 --node-type t3.medium --nodes 1 --nodes-min 1 --nodes-max 2 --region eu-north-1
# =========================

aws eks update-kubeconfig --name eks-cluster-204 --region eu-north-1
# =========================

eksctl get cluster --name eks-cluster-204 --region eu-north-1
# ==========================
##copy one after the order in this stage and paste

kubectl config current-context
kubectl cluster-info
kubectl get ns
kubectl get nodes
kubectl config svc
kubectl get events
kubectl get pods
kubectl get po
kubectl log <podName>

# =========================

# To confirm

kubectl --version
aws --version

# ======================
## To delete all created resources
eksctl delete cluster --name eks-cluster-204 --region eu-north-1

kubectl get pods --all-namespaces

