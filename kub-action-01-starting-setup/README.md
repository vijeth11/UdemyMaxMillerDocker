### Commands used to run kubernetes

1. Build the image

    <code>
        docker build -t kube-first-app .
    </code>

2. create a kubernetes deployment of above image

    <code>
        kubectl create deployment first-kube-app --image=kube-first-app
    </code>

3. check the pods and deployment

    <code>
        kubectl get deployments
        kubectl get pods
    </code>

4. to access the application running pod need to expose the ports of kubernetes (here we are using LoadBalancer type to handle requests if your application does not support use default ClusterIP) (port the one my node js app is exposed inside cluster)

    <code>
        kubectl expose deployment first-kube-app --port=8080 --type=LoadBalancer
    </code>
5. check the services now to see if it is created

    <code>
        kubectl get services
    </code>

6. now forward the service url to be accessible by browser (http://localhost:8080)

    <code>
        kubectl port-forward service/first-kube-app 8080:8080
    </code>

7. to scale up manually (to see scalling in browser go to /error and then back if page still loads means loadbalancer is shuffling requests between the pods)

    <code>
        kubectl scale deployment/first-kube-app --replicas=3
    </code>

8. to scale down  

    <code>
        kubectl scal deployment/first-kube-app --replicas=1
    </code>

9. to re-deploy with new images (versioning is required otherwise kubernetes will not pull)(in kubernetes cmd you need to replace old image name of deployment with new image name with version)

    <code>
        docker build -t kube-first-app:v2 .
        kubectl set image deployment/first-kube-app kube-first-app=kube-first-app:v2
    </code>

10. if there is an error occurred during deployment of new image (ex: wrong version number) it will cause kubernetes run multiple pods 1 with old version and other pod with new failed version. Below cmd will roll it back

    <code>
        kubectl rollout undo deployment/first-kube-app
        kubectl get pods
        kubectl rollout history deployment/first-kube-app
    </code>

11. command to clean up or remove services and deployment

    <code>
        kubectl delete service first-kube-app
        kubectl delete deployment first-kube-app
        kubectl get services
    </code>