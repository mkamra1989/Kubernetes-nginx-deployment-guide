# Kubernetes-nginx-deployment-guide

# Kubernetes Nginx Deployment Guide

## Overview
This guide documents the complete process of creating, deploying, updating, and managing an nginx deployment in Kubernetes, including rollout strategies, rollback procedures, and error recovery.

---

## Table of Contents
1. [Initial Setup](#initial-setup)
2. [Deployment Creation](#deployment-creation)
3. [Service Exposure](#service-exposure)
4. [Image Updates and Rollouts](#image-updates-and-rollouts)
5. [Rollback Procedures](#rollback-procedures)
6. [Error Scenarios and Recovery](#error-scenarios-and-recovery)
7. [Validation and Monitoring](#validation-and-monitoring)
8. [Key Commands Reference](#key-commands-reference)

---

## Initial Setup

### Prerequisites
- Kubernetes cluster running (Minikube, Docker Desktop, or cloud provider)
- kubectl CLI installed and configured
- Access to container registry (Docker Hub for nginx images)

### Verify Cluster Connection
```bash
# Check current context
kubectl config current-context

# View cluster information
kubectl cluster-info

# View complete kubectl configuration
kubectl config view
```

**Example Output:**
```
Current Context: minikube
Kubernetes control plane is running at https://127.0.0.1:63334
```

---

## Deployment Creation

### 1. Create Deployment YAML

**File: `nginx-deployment.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

**Key Configuration:**
- **Replicas:** 3 pods for high availability
- **Image:** nginx:latest
- **Port:** Container port 80 exposed
- **Selector:** Matches pods with label `app=nginx`

### 2. Apply Deployment
```bash
kubectl apply -f nginx-deployment.yaml
```

**Output:**
```
deployment.apps/nginx-deployment created
```

### 3. Verify Deployment
```bash
# Check deployment status
kubectl get deployments

# View detailed deployment information
kubectl describe deployment nginx-deployment

# List pods
kubectl get pods -l app=nginx
```

**Expected Output:**
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           30s

NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-59f86b59ff-28dbk   1/1     Running   0          47s
nginx-deployment-59f86b59ff-nr2zn   1/1     Running   0          47s
nginx-deployment-59f86b59ff-r9hcp   1/1     Running   0          47s
```

---

## Service Exposure

### 1. Create Service YAML

**File: `nginx-service.yaml`**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
  labels:
    app: nginx
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

**Service Configuration:**
- **Type:** LoadBalancer (exposes service externally)
- **Selector:** Routes traffic to pods with `app=nginx` label
- **Port Mapping:** External port 80 → Pod port 80

### 2. Apply Service
```bash
kubectl apply -f nginx-service.yaml
```

**Output:**
```
service/nginx-service created
```

### 3. Verify Service
```bash
# Check service status
kubectl get services

# View detailed service information
kubectl describe service nginx-service
```

**Service Details:**
```
NAME            TYPE           CLUSTER-IP    EXTERNAL-IP   PORT(S)        AGE
nginx-service   LoadBalancer   10.98.70.25   <pending>     80:30080/TCP   29d

Endpoints: 10.244.0.23:80,10.244.0.24:80,10.244.0.25:80
```

**Key Points:**
- **Cluster IP:** Internal cluster IP (10.98.70.25)
- **NodePort:** 30080 (accessible on node)
- **Endpoints:** All 3 pod IPs registered
- **External IP:** `<pending>` is normal for local clusters (Minikube/Docker Desktop)

---

## Image Updates and Rollouts

### 1. Update Deployment Image
```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.25
```

**Output:**
```
deployment.apps/nginx-deployment image updated
```

### 2. Monitor Rollout Progress
```bash
kubectl rollout status deployment/nginx-deployment
```

**Rollout Process Output:**
```
Waiting for deployment "nginx-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "nginx-deployment" rollout to finish: 1 old replicas are pending termination...
deployment "nginx-deployment" successfully rolled out
```

### 3. Verify Updated Pods
```bash
# Check pod status
kubectl get pods -l app=nginx

# Verify image version
kubectl describe deployment nginx-deployment | grep Image:
```

**Output:**
```
Image: nginx:1.25

NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-5fd577784b-gq99t   1/1     Running   0          33s
nginx-deployment-5fd577784b-h2wd4   1/1     Running   0          17s
nginx-deployment-5fd577784b-hgskf   1/1     Running   0          13s
```

**Rolling Update Strategy:**
- Kubernetes creates new pods with updated image
- New pods are verified as ready before old pods are terminated
- Ensures zero downtime during updates
- Default strategy: RollingUpdate (maxSurge: 25%, maxUnavailable: 25%)

---

## Rollback Procedures

### 1. View Rollout History
```bash
kubectl rollout history deployment/nginx-deployment
```

**Output:**
```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

### 2. View Specific Revision Details
```bash
kubectl rollout history deployment/nginx-deployment --revision=2
```

**Output:**
```
deployment.apps/nginx-deployment with revision #2
Pod Template:
  Labels:	app=nginx
  Containers:
   nginx:
    Image:	nginx:1.25
    Port:	80/TCP
```

### 3. Perform Rollback
```bash
# Rollback to previous revision
kubectl rollout undo deployment/nginx-deployment

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

**Output:**
```
deployment.apps/nginx-deployment rolled back
```

### 4. Monitor Rollback Status
```bash
kubectl rollout status deployment/nginx-deployment
```

**Output:**
```
Waiting for deployment "nginx-deployment" rollout to finish: 1 old replicas are pending termination...
deployment "nginx-deployment" successfully rolled out
```

### 5. Verify Rollback
```bash
# Check pods
kubectl get pods -l app=nginx

# Verify image reverted
kubectl describe deployment nginx-deployment | grep Image:
```

**Output:**
```
Image: nginx:latest

NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-59f86b59ff-fqtf6   1/1     Running   0          22s
nginx-deployment-59f86b59ff-xshvb   1/1     Running   0          18s
nginx-deployment-59f86b59ff-zf9hh   1/1     Running   0          15s
```

---

## Error Scenarios and Recovery

### Scenario: Broken Image Tag

#### 1. Deploy Broken Image
```bash
kubectl set image deployment/nginx-deployment nginx=nginx:broken-tag
```

**Output:**
```
deployment.apps/nginx-deployment image updated
```

#### 2. Observe Failure
```bash
# Wait for pods to attempt pulling image
sleep 10

# Check pod status
kubectl get pods -l app=nginx
```

**Output:**
```
NAME                                READY   STATUS             RESTARTS   AGE
nginx-deployment-5766b597fb-vsp27   0/1     ImagePullBackOff   0          18s
nginx-deployment-59f86b59ff-fqtf6   1/1     Running            0          2m8s
nginx-deployment-59f86b59ff-xshvb   1/1     Running            0          2m4s
nginx-deployment-59f86b59ff-zf9hh   1/1     Running            0          2m1s
```

**Key Observations:**
- New pod stuck in `ImagePullBackOff` state
- Old pods remain running (3/3 healthy)
- Service continues to work with existing pods
- **Zero downtime maintained**

#### 3. View Error Details
```bash
kubectl describe pod nginx-deployment-5766b597fb-vsp27 | grep -A 5 "Events:"
```

**Output:**
```
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  29s                default-scheduler  Successfully assigned default/nginx-deployment-5766b597fb-vsp27 to minikube
  Normal   BackOff    27s                kubelet            Back-off pulling image "nginx:broken-tag"
  Warning  Failed     27s                kubelet            Error: ImagePullBackOff
```

#### 4. Check Rollout Status
```bash
kubectl rollout status deployment/nginx-deployment --timeout=10s
```

**Output:**
```
Waiting for deployment "nginx-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
error: timed out waiting for the condition
```

#### 5. Recover Using Rollback
```bash
kubectl rollout undo deployment/nginx-deployment
```

**Output:**
```
deployment.apps/nginx-deployment rolled back
```

#### 6. Verify Recovery
```bash
# Monitor rollback
kubectl rollout status deployment/nginx-deployment

# Check pods
kubectl get pods -l app=nginx

# Verify image
kubectl describe deployment nginx-deployment | grep Image:
```

**Output:**
```
deployment "nginx-deployment" successfully rolled out

NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-59f86b59ff-fqtf6   1/1     Running   0          3m27s
nginx-deployment-59f86b59ff-xshvb   1/1     Running   0          3m23s
nginx-deployment-59f86b59ff-zf9hh   1/1     Running   0          3m20s

Image: nginx:latest
```

**Recovery Success:**
- ✅ Failed pod automatically removed
- ✅ All 3 pods running with stable image
- ✅ Service fully operational
- ✅ Zero downtime throughout entire process

---

## Validation and Monitoring

### 1. Deployment Status
```bash
kubectl get deployment nginx-deployment
```

**Output:**
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           13m
```

**Status Indicators:**
- **READY:** 3/3 (all replicas ready)
- **UP-TO-DATE:** 3 (all replicas updated to latest spec)
- **AVAILABLE:** 3 (all replicas available to serve traffic)

### 2. Pod States
```bash
kubectl get pods -l app=nginx -o wide
```

**Output:**
```
NAME                                READY   STATUS    RESTARTS   AGE     IP            NODE
nginx-deployment-59f86b59ff-fqtf6   1/1     Running   0          4m22s   10.244.0.23   minikube
nginx-deployment-59f86b59ff-xshvb   1/1     Running   0          4m18s   10.244.0.24   minikube
nginx-deployment-59f86b59ff-zf9hh   1/1     Running   0          4m15s   10.244.0.25   minikube
```

**Pod Health Indicators:**
- **READY:** 1/1 (container ready)
- **STATUS:** Running
- **RESTARTS:** 0 (no crashes)
- **IP:** Assigned pod IPs
- **NODE:** Running on minikube node

### 3. Service Exposure
```bash
kubectl describe service nginx-service
```

**Output:**
```
Name:                     nginx-service
Namespace:                default
Labels:                   app=nginx
Selector:                 app=nginx
Type:                     LoadBalancer
IP:                       10.98.70.25
Port:                     <unset>  80/TCP
TargetPort:               80/TCP
NodePort:                 <unset>  30080/TCP
Endpoints:                10.244.0.23:80,10.244.0.24:80,10.244.0.25:80
Session Affinity:         None
External Traffic Policy:  Cluster
```

**Service Validation:**
- ✅ Selector matches pod labels
- ✅ All 3 pod endpoints registered
- ✅ Port mapping configured correctly
- ✅ LoadBalancer type for external access

### 4. ReplicaSet Versions
```bash
kubectl get replicaset -l app=nginx
```

**Output:**
```
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-5766b597fb   0         0         0       4m2s   (broken-tag - failed)
nginx-deployment-59f86b59ff   3         3         3       14m    (nginx:latest - active)
nginx-deployment-5fd577784b   0         0         0       10m    (nginx:1.25 - previous)
```

**ReplicaSet Analysis:**
- **Active RS:** 59f86b59ff (3 pods running)
- **Previous RS:** 5fd577784b (scaled to 0, kept for rollback)
- **Failed RS:** 5766b597fb (scaled to 0, kept for history)
- Kubernetes maintains old ReplicaSets for quick rollback capability

### 5. Rollout History
```bash
kubectl rollout history deployment/nginx-deployment
```

**Output:**
```
REVISION  CHANGE-CAUSE
2         <none>
4         <none>
5         <none>
```

**View Specific Revision:**
```bash
kubectl rollout history deployment/nginx-deployment --revision=5
```

**Output:**
```
deployment.apps/nginx-deployment with revision #5
Pod Template:
  Labels:	app=nginx
	pod-template-hash=59f86b59ff
  Containers:
   nginx:
    Image:	nginx:latest
    Port:	80/TCP
```

**Revision Timeline:**
1. **Revision 1:** Initial deployment (nginx:latest)
2. **Revision 2:** Updated to nginx:1.25
3. **Revision 3:** Rolled back to nginx:latest
4. **Revision 4:** Attempted nginx:broken-tag (failed)
5. **Revision 5:** Rolled back to nginx:latest (current)

---

## Key Commands Reference

### Deployment Management
```bash
# Create/Update deployment
kubectl apply -f nginx-deployment.yaml

# Get deployment status
kubectl get deployments
kubectl get deployment nginx-deployment

# Describe deployment
kubectl describe deployment nginx-deployment

# Delete deployment
kubectl delete deployment nginx-deployment
```

### Pod Management
```bash
# List pods
kubectl get pods
kubectl get pods -l app=nginx
kubectl get pods -l app=nginx -o wide

# Describe pod
kubectl describe pod <pod-name>

# View pod logs
kubectl logs <pod-name>

# Execute command in pod
kubectl exec -it <pod-name> -- /bin/bash
```

### Service Management
```bash
# Create/Update service
kubectl apply -f nginx-service.yaml

# Get service status
kubectl get services
kubectl get service nginx-service

# Describe service
kubectl describe service nginx-service

# Delete service
kubectl delete service nginx-service
```

### Image Updates
```bash
# Update image
kubectl set image deployment/nginx-deployment nginx=nginx:1.25

# Update with record (adds to CHANGE-CAUSE)
kubectl set image deployment/nginx-deployment nginx=nginx:1.25 --record
```

### Rollout Management
```bash
# Check rollout status
kubectl rollout status deployment/nginx-deployment

# View rollout history
kubectl rollout history deployment/nginx-deployment

# View specific revision
kubectl rollout history deployment/nginx-deployment --revision=2

# Rollback to previous revision
kubectl rollout undo deployment/nginx-deployment

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=1

# Pause rollout
kubectl rollout pause deployment/nginx-deployment

# Resume rollout
kubectl rollout resume deployment/nginx-deployment

# Restart deployment (recreate all pods)
kubectl rollout restart deployment/nginx-deployment
```

### ReplicaSet Management
```bash
# List ReplicaSets
kubectl get replicaset
kubectl get replicaset -l app=nginx

# Describe ReplicaSet
kubectl describe replicaset <replicaset-name>
```

### Scaling
```bash
# Scale deployment
kubectl scale deployment/nginx-deployment --replicas=5

# Autoscale deployment
kubectl autoscale deployment/nginx-deployment --min=3 --max=10 --cpu-percent=80
```

### Troubleshooting
```bash
# View events
kubectl get events --sort-by=.metadata.creationTimestamp

# View logs from all pods
kubectl logs -l app=nginx --all-containers=true

# Port forward to pod
kubectl port-forward <pod-name> 8080:80

# Port forward to service
kubectl port-forward service/nginx-service 8080:80
```

### Cluster Information
```bash
# Current context
kubectl config current-context

# List contexts
kubectl config get-contexts

# Switch context
kubectl config use-context <context-name>

# Cluster info
kubectl cluster-info

# View config
kubectl config view

# Get nodes
kubectl get nodes
```

---

## Best Practices

### 1. Deployment Strategy
- Use **RollingUpdate** strategy for zero-downtime deployments
- Configure appropriate `maxSurge` and `maxUnavailable` values
- Always test updates in staging environment first

### 2. Resource Management
- Define resource requests and limits
- Use horizontal pod autoscaling for variable load
- Monitor resource usage regularly

### 3. Health Checks
- Implement liveness probes to detect unhealthy containers
- Implement readiness probes to control traffic routing
- Set appropriate probe timeouts and thresholds

### 4. Version Control
- Store YAML files in version control (Git)
- Use `--record` flag to track changes in rollout history
- Tag images with specific versions instead of `latest`

### 5. Monitoring and Logging
- Implement centralized logging solution
- Set up monitoring and alerting
- Regularly review pod logs and events

### 6. Security
- Use specific image tags, not `latest`
- Scan images for vulnerabilities
- Implement network policies
- Use RBAC for access control
- Store secrets in Kubernetes Secrets, not in YAML files

### 7. Rollback Strategy
- Always test rollback procedures
- Keep multiple revisions in history
- Document rollback procedures for production

---

## Troubleshooting Guide

### Issue: Pods Not Starting

**Symptoms:**
- Pods stuck in `Pending`, `ContainerCreating`, or `CrashLoopBackOff`

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get events
```

**Common Causes:**
- Insufficient cluster resources
- Image pull errors
- Configuration errors
- Volume mount issues

### Issue: ImagePullBackOff

**Symptoms:**
- Pod status shows `ImagePullBackOff` or `ErrImagePull`

**Diagnosis:**
```bash
kubectl describe pod <pod-name> | grep -A 10 "Events:"
```

**Solutions:**
- Verify image name and tag are correct
- Check image registry credentials
- Ensure image exists in registry
- Check network connectivity to registry

### Issue: Service Not Accessible

**Symptoms:**
- Cannot access service from outside cluster

**Diagnosis:**
```bash
kubectl get service nginx-service
kubectl describe service nginx-service
kubectl get endpoints nginx-service
```

**Solutions:**
- Verify service selector matches pod labels
- Check if pods are ready and running
- Verify port mappings
- For LoadBalancer, check cloud provider configuration

### Issue: Rollout Stuck

**Symptoms:**
- Rollout status shows waiting indefinitely

**Diagnosis:**
```bash
kubectl rollout status deployment/nginx-deployment
kubectl get pods -l app=nginx
kubectl describe deployment nginx-deployment
```

**Solutions:**
- Check pod events for errors
- Verify image availability
- Check resource constraints
- Consider rolling back: `kubectl rollout undo deployment/nginx-deployment`

---

## Summary

This guide covered:
- ✅ Creating and deploying nginx in Kubernetes
- ✅ Exposing deployment via LoadBalancer service
- ✅ Performing rolling updates with zero downtime
- ✅ Monitoring rollout progress
- ✅ Rolling back to previous versions
- ✅ Handling error scenarios and recovery
- ✅ Comprehensive validation of all components
- ✅ Best practices and troubleshooting

**Key Takeaways:**
1. Kubernetes rolling updates ensure zero downtime
2. Failed deployments don't affect running pods
3. Rollback capability provides quick recovery
4. Proper monitoring and validation are essential
5. ReplicaSets maintain version history for rollbacks

---

## Additional Resources

- [Kubernetes Official Documentation](https://kubernetes.io/docs/)
- [kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)
- [Deployment Strategies](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Service Types](https://kubernetes.io/docs/concepts/services-networking/service/)

---

**Document Version:** 1.0  
**Last Updated:** 2026-07-04  
**Author:** Kubernetes Deployment Guide
