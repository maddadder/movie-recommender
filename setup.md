### Setup
  - docs start here https://github.com/maddadder/[REDACTED-connstring]://-operator/blob/master/docs/quickstart.md#deployment-options
  - Run the following
    ```
    git clone https://github.com/maddadder/[REDACTED-connstring]://-operator
    cd [REDACTED-connstring]://-operator
    microk8s helm3 install [REDACTED-connstring]://-operator ./charts/[REDACTED-connstring]://-operator
    #microk8s helm3 install [REDACTED-connstring]://-operator-ui ./charts/[REDACTED-connstring]://-operator-ui
    #microk8s kubectl port-forward svc/[REDACTED-connstring]://-operator-ui 8081:80
    ```
    
    # create a Postgres cluster
    ```
    #cd into this folder
    microk8s kubectl create -f ./minimal-[REDACTED-connstring]://-manifest.yaml
    # go get the secret of zalando.acid-minimal-cluster.credentials.[REDACTED-connstring]://.acid.zalan.do and save in docker file
    # rename Dockerfile.example to Dockerfile
    #kubectl -n default expose deployment acid-minimal-cluster-0 --port=5432
    # get name of master pod of acid-minimal-cluster
    export PGMASTER=$(microk8s kubectl get pods -o jsonpath={.items..metadata.name} -l application=spilo,cluster-name=acid-minimal-cluster,spilo-role=master -n default)

    # set up port forward
    microk8s kubectl port-forward $PGMASTER 6432:5432 -n default

    # This works better:
    while true; do kubectl port-forward --namespace default pod/acid-minimal-cluster-0 5432:5432; done
    ```
#### build the image with the secret
```
docker-compose build
docker push 192.168.1.151:32000/movie-recommender:1.0.41
helm upgrade movie-recommender ./movie-recommender --namespace default
```
#### reinstalling
- microk8s kubectl get pdb
- then delete it if you get an error about an existing pdb
- then run microk8s kubectl delete -f ./minimal-[REDACTED-connstring]://-manifest.yaml
- then run microk8s kubectl apply -f ./minimal-[REDACTED-connstring]://-manifest.yaml


### patch [REDACTED-connstring]://s to use nodeport (if installed)
```
# just keep in mind this will reset after a period of time
kubectl patch svc acid-minimal-cluster --patch '{"spec": { "type": "NodePort", "ports": [ { "nodePort": 30001, "port": 5432, "protocol": "TCP", "targetPort": 5432 } ] } }'
```

### Postgres Admin Tasks with pgAdmin4
```
while true; do kubectl port-forward --namespace default pod/acid-minimal-cluster-0 5432:5432; done
Then connect via pg-admin-4
```