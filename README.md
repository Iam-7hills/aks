az login --use-device-code

az account set --subscription "AKSDemo"

az aks get-credentials --resource-group rg_aksnginx_demo --name aks-nginx-ingress-demo --file "c:\vinodh\AKS\kube_config.yaml"

1. VNET (Already Created)
	1. Subnet_AKS
	2. Subnet_APPGW
	
2. Install AKS

	Deploy Apps and Services
	Deploy Nginx controller
	https://github.com/kubernetes/ingress-nginx/blob/main/deploy/static/provider/cloud/deploy.yaml
	Deploy Ingress Rule

3. Create Public IP

4.Create App Gateway and Attach Public IP

5. Test the Connection


Trouble shooting steps:
-----------------------

kubectl run testpod --rm -it --image=busybox -- /bin/sh


kubectl run testpod --rm -it --image=alpine -- sh


apk add curl

wget -qO- --header="Host: www.iam7hills.com" http://10.0.0.8/first_app
wget -qO- --header="Host: www.iam7hills.com" http://10.0.0.8/second_app
wget -qO- --header="Host: www.iam7hills.com" http://10.0.0.8/third_app


wget -qO- http://first-app-svc/first_a


