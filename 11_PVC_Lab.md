# K8s | PVC Lab

**Problem Statement:-**

In this lab we will add persistent volume to our MySQL service and will try to recreate without worrying too much on which node it will get created:

By the end of this lab, you have a fully functional durable Attendance functionality.

What you will not have is various advanced features such as:
- Autoscaling
- Deciding which app should get deployed on which node.
- Running a nightly scheduled operation to send emails. 
- Putting boundaries on resources usages

### PVC

We can create the PVC to claim it.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-volume-<name>
spec:
  storageClassName: gp2
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Create the PVC in Kubernetes

```shell
kubectl apply -f mysql-pvc.yaml
```

### MySQL

Now let's update the MySQL deployment to use this PVC.

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: empms-db-<name>
  name: empms-db-<name>
spec:
  replicas: 1
  selector:
    matchLabels:
      app: empms-db-<name>
  template:
    metadata:
      labels:
        app: empms-db-<name>
    spec:
      containers:
      - image: opstree/empms-db:1.0
        imagePullPolicy: Always
        name: empms-db
        ports:
        - containerPort: 3306
        env:
        - name: MYSQL_DATABASE
          value: attendancedb
        volumeMounts:
        - mountPath: /var/lib/mysql
          name: db-storage
      volumes:
      - name: db-storage
        persistentVolumeClaim:
          claimName: mysql-volume-<name>
```

Once the manifest is updated, let's apply it.

```shell
kubectl apply -f mysql-deployment.yaml
```

Verify the pods

```shell
kubectl get pods
```

## Validation

Let's try to delete and re-create the deployment and see if data persists.

```shell
kubectl delete -f mysql-deployment.yaml
```

```shell
kubectl apply -f mysql-deployment.yaml
```

```shell
kubectl exec -it empms-db-xxx bash
```

```shell
mysql -u root -p
```

```SQL
SHOW DATABASES;
```
