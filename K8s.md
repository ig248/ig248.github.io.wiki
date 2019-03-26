### Delete all pods matching status or name
```
kubectl get pods | grep Status-or-name | awk '{print $1;}' | xargs kubectl delete pod
```