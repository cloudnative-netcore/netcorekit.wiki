# 1. Prepare Environment
* Install docker ([Docker for windows ](https://docs.docker.com/docker-for-windows/))
* Install [kubernetes dashboard](https://github.com/kubernetes/dashboard)
# 2. Build container name vndg/todoapi:latest
* `docker build -f samples/TodoApi/Dockerfile . -t vndg/todoapi:latest`
# 3. Apply to kubernetes
* run command on the project `kubectl apply -f samples/TodoApi/App_Build/k8s`
# 4. View on kubernetes dashboard
![Pods](https://image.ibb.co/n0JZV9/pods.png)
# 5. Run TodoApp
![Todo List UI ](https://image.ibb.co/e3TOOU/todoUI.png)
# 6. Delete system 
* run command on the project `kubectl delete -f samples/TodoApi/App_Build/k8s`