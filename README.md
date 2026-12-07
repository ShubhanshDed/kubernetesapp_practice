original repo----> vprofile-project-kubeapp


what we did -------->
1========  we have created app deployment files in 
----> vprofile-project-skelkube
but have created the kops instance clusters and havent uploaded it 



----------------------what to do now-------------------
1---> clone the repo to the cluster
2---> create ingress controller cmd for that (kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.1.3/deploy/static/provider/aws/deploy.yaml
)
3---> this will create a namespace (ingress-nginx) and a pod (ingress-nginx-controller)
4---> a load balancer will start the provisioning once started
5---> go into repo in the cluster on instance and to the path where all the files are 
6--->kubectl create -f dbpvc.yaml this will create avolume on aws account of 3gb
7--->kubectl create -f . (this will create all the files ignoring the dbpvc.yaml) wait 10 min
8--->kubectl get pods (4 pods should be running , deployment,services also)
9---> ip adresses of the pods and services
10---> kubectl get sc (storage class) we want the default one cause mention in the file
11---> kubectl describe ingress (get the end point and connect it to the domain,address(domain) to match with load balancer ,  DNS --- CNAME + vprofile +value(endpoint what we got of loadbalancer
12---> http://domain
13--->username - admin_vp same pass
14---> to delete (kubectl delete -f .) 
kops delete cluster --name==
