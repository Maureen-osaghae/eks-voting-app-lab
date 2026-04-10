# 🚀 Deploying a Cloud Native Voting App on Amazon EKS

A hands-on lab walkthrough for deploying a fully containerised, cloud-native voting application on **Amazon EKS (Elastic Kubernetes Service)**. The app uses a React frontend, a Go API, and a MongoDB ReplicaSet backend — all orchestrated with Kubernetes.

---

## 📋 Table of Contents

- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Lab Steps](#lab-steps)
  - [Step 1 – Review Lab Resources & EKS Cluster Status](#step-1--review-lab-resources--eks-cluster-status)
  - [Step 2 – Connect to EC2 via Instance Connect](#step-2--connect-to-ec2-via-instance-connect)
  - [Step 3 – Install Kubernetes Tools & Utilities](#step-3--install-kubernetes-tools--utilities)
  - [Step 4 – Cloud Native App Architecture Review](#step-4--cloud-native-app-architecture-review)
  - [Step 5 – Deploy MongoDB ReplicaSet](#step-5--deploy-mongodb-replicaset)
  - [Step 6 – Deploy the API](#step-6--deploy-the-api)
  - [Step 7 – Deploy the Frontend](#step-7--deploy-the-frontend)
  - [Step 8 – Test the Full Application](#step-8--test-the-full-application)
- [Kubernetes Resources Used](#kubernetes-resources-used)
- [Application Components](#application-components)

---

## Architecture Overview

The voting application exposes a web UI where users can vote on one of 6 programming languages: **C#, Python, JavaScript, Go, Java, and NodeJS**.

```
Browser → React Frontend (ELB:80) → Go API (ELB:80) → MongoDB ReplicaSet
```

### High-Level Architecture

![App Architecture](images/image13.png)

### Detailed Component Diagram

![Component Diagram](images/image14.png)

### Vote Flow (Sequence Diagram)

![Vote Sequence](images/image15.png)

---

## Prerequisites

- An AWS account with an active EKS cluster (`Cluster-1`) in **Active** state
- EC2 instance named `cloudacademylabs` (for kubectl management) — running within 1–2 mins
- EC2 Worker Node (`Cluster-1-___-Node`) — takes **15–20 minutes** after the EKS cluster becomes Active
- EC2 instance `eks.launch.instance` (auto-provisions the cluster in the background)

---

## Lab Steps

### Step 1 – Review Lab Resources & EKS Cluster Status

1. In the AWS Console search bar, enter **EKS** and navigate to **Clusters**.
2. Confirm `Cluster-1` is in **Active** state (can take 15–20 minutes).

![EKS Cluster Active](images/image1.png)

3. Navigate to the **EC2 Console** and confirm the following 3 instances are **Running**:

| Instance | Purpose | Ready In |
|---|---|---|
| `Cluster-1-___-Node` | EKS Worker Node | 15–20 min after cluster Active |
| `cloudacademylabs` | kubectl management host | 1–2 min |
| `eks.launch.instance` | Cluster provisioning (background) | 1–2 min |

![EC2 Instances Running](images/image2.png)

> ⏳ **Note:** Be patient — the Worker Node only appears after the EKS cluster reaches Active state.

---

### Step 2 – Connect to EC2 via Instance Connect

1. In the AWS Console, navigate to **EC2 → Instances**.
2. Select the `cloudacademylabs` instance.

![Select Instance](images/image3.png)

3. Click **Connect** → **EC2 Instance Connect** → **Connect**.

![EC2 Instance Connect](images/image4.png)

A browser-based terminal shell will open — this is where all subsequent commands are run.

---

### Step 3 – Install Kubernetes Tools & Utilities

#### Install `kubectl`

The following installs the `kubectl` version that matches your EKS cluster version:

```bash
# Get the EKS Cluster Version
export K8S_VERSION=$(aws eks describe-cluster --name Cluster-1 \
  --query "cluster.version" --output text)

echo "Cluster Version: $K8S_VERSION"

# Download the matching kubectl version
curl -LO "https://dl.k8s.io/release/v${K8S_VERSION}.0/bin/linux/amd64/kubectl"

# Install
chmod +x ./kubectl
sudo mv ./kubectl /usr/local/bin/kubectl
export PATH=/usr/local/bin:$PATH
```

![kubectl install output](images/image6.png)

Verify `kubectl` is working:

```bash
kubectl version --client=true
```

![kubectl version](images/image7.png)

---

#### Configure AWS CLI & Connect to EKS

Retrieve your EKS cluster name:

```bash
EKS_CLUSTER_NAME=$(aws eks list-clusters --region us-west-2 \
  --query clusters[0] --output text)

echo $EKS_CLUSTER_NAME
```

![EKS cluster name](images/image8.png)

Update your local `kubeconfig` with the EKS cluster credentials:

```bash
aws eks update-kubeconfig --name $EKS_CLUSTER_NAME --region us-west-2
```

![update-kubeconfig](images/image9.png)

Verify the config was written correctly:

```bash
cat ~/.kube/config
```

![kubeconfig contents](images/image10.png)

---

#### Verify Worker Nodes

List the cluster worker nodes:

```bash
kubectl get nodes
```

![get nodes](images/image11.png)

Describe nodes in detail:

```bash
kubectl describe nodes
```

![describe nodes](images/image12.png)

---

### Step 4 – Cloud Native App Architecture Review

The application has **3 main components**:

#### 1. Frontend (React)

- **Container image:** `cloudacademydevops/frontend:v10`
- **Source code:** [voteapp-frontend-react-2020](https://github.com/cloudacademy/voteapp-frontend-react-2020)
- **Kubernetes resources:**
  - `Deployment` — 2 pods, listening on port `8080`
  - `Service` (type: `LoadBalancer`) — public ELB on port `80`, forwarding to `8080`

> The frontend Deployment is configured with the API's ELB FQDN so the UI can make AJAX requests to the API.

#### 2. API (Go)

- **Container image:** `cloudacademydevops/api:v2`
- **Source code:** [voteapp-api-go](https://github.com/cloudacademy/voteapp-api-go)
- **Kubernetes resources:**
  - `Deployment` — 2 pods, listening on port `8080`
  - `Service` (type: `LoadBalancer`) — public ELB on port `80`, forwarding to `8080`
- **Endpoints:**

  | Method | Endpoint |
  |---|---|
  | GET | `/languages` |
  | GET | `/languages/{name}` |
  | GET | `/languages/{name}/vote` |
  | GET | `/ok` |
  | POST | `/languages/{name}` |
  | DELETE | `/languages/{name}` |

#### 3. MongoDB Database (ReplicaSet)

- Configured as a **ReplicaSet**: 1 Primary + 2 Secondary nodes
- **Kubernetes resources:**
  - `StatefulSet` — 3 pods, listening on port `27017`
  - `Service` (headless) — stable DNS names for each pod
  - `PersistentVolume` × 3 — one per pod
  - `PersistentVolumeClaim` × 3 — binds each PV to a pod

![MongoDB ReplicaSet](images/image16.png)

---

### Step 5 – Deploy the Cloud Native Application

Create the `cloudacademy` namespace to contain all application resources:

```bash
cat << EOF | kubectl apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: cloudacademy
  labels:
    name: cloudacademy
EOF
```

![namespace created](images/image17.png)

Verify services are running:

```bash
kubectl get svc
```

---

## Kubernetes Resources Used

| Resource | Purpose |
|---|---|
| `Namespace` | Isolates all app resources under `cloudacademy` |
| `Secret` | Stores sensitive config (e.g. MongoDB credentials) |
| `Deployment` | Manages frontend and API pod replicas |
| `Service` (LoadBalancer) | Exposes frontend & API via public AWS ELB |
| `Service` (Headless) | Stable DNS for MongoDB StatefulSet pods |
| `StatefulSet` | Manages MongoDB pods with stable identity & storage |
| `PersistentVolume` | AWS EBS-backed storage for each MongoDB pod |
| `PersistentVolumeClaim` | Binds PVs to StatefulSet pods |

---

## Application Components

```
┌─────────────────────────────────────────────┐
│              Internet / Browser             │
└───────────────┬─────────────────────────────┘
                │ port 80
┌───────────────▼─────────────────────────────┐
│     Frontend Service (AWS ELB)              │
│     React App — 2 pods on port 8080         │
└───────────────┬─────────────────────────────┘
                │ AJAX — port 80
┌───────────────▼─────────────────────────────┐
│     API Service (AWS ELB)                   │
│     Go App — 2 pods on port 8080            │
└───────────────┬─────────────────────────────┘
                │ port 27017
┌───────────────▼─────────────────────────────┐
│     MongoDB ReplicaSet (Headless Service)   │
│     Primary + 2 x Secondary — StatefulSet   │
│     3 x PersistentVolumes (AWS EBS)         │
└─────────────────────────────────────────────┘
```

---

## 🛠️ Tools Used

![AWS](https://img.shields.io/badge/AWS-EKS-orange?logo=amazonaws)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1.x-blue?logo=kubernetes)
![Docker](https://img.shields.io/badge/Docker-Containers-blue?logo=docker)
![Go](https://img.shields.io/badge/API-Go-cyan?logo=go)
![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-green?logo=mongodb)

---

## Step 5 – Deploy MongoDB ReplicaSet

Set the `cloudacademy` namespace as your default:

```bash
kubectl config set-context --current --namespace cloudacademy
```

### 5.1 Check Available Storage Classes

```bash
kubectl get storageclass
```

![Storage classes](images/image19.png)

We'll use the default **GP2** storage class for MongoDB.

### 5.2 Deploy the MongoDB StatefulSet

![MongoDB StatefulSet diagram](images/image18.png)

```bash
cat << EOF | kubectl apply -f -
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mongo
  namespace: cloudacademy
spec:
  serviceName: mongo
  replicas: 3
  selector:
    matchLabels:
      role: db
  template:
    metadata:
      labels:
        role: db
        env: demo
        replicaset: rs0.main
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchExpressions:
                - key: replicaset
                  operator: In
                  values:
                  - rs0.main
              topologyKey: kubernetes.io/hostname
      terminationGracePeriodSeconds: 10
      containers:
      - name: mongo
        image: mongo:4.2
        command:
        - "numactl"
        - "--interleave=all"
        - "mongod"
        - "--wiredTigerCacheSizeGB"
        - "0.1"
        - "--bind_ip"
        - "0.0.0.0"
        - "--replSet"
        - "rs0"
        ports:
        - containerPort: 27017
        volumeMounts:
        - name: mongodb-persistent-storage-claim
          mountPath: /data/db
  volumeClaimTemplates:
  - metadata:
      name: mongodb-persistent-storage-claim
    spec:
      accessModes:
      - ReadWriteOnce
      storageClassName: gp2
      resources:
        requests:
          storage: 0.5Gi
EOF
```

![StatefulSet created](images/image20.png)

> ⚠️ Note: The `--auth` flag has not been enabled on MongoDB — this is intentional to simplify the lab setup.

### 5.3 Monitor Pod Launch Sequence

Wait until all 3 MongoDB pods (`mongo-0`, `mongo-1`, `mongo-2`) reach **Running** status:

```bash
kubectl get pods --watch
```

![Pods watch](images/image21.png)

View pods with the `db` label:

```bash
kubectl get pods -l role=db
```

![Pods by label](images/image22.png)

Display Pods, Persistent Volumes, and Persistent Volume Claims:

```bash
kubectl get pod,pv,pvc
```

![PV and PVC](images/image23.png)

### 5.4 Create the MongoDB Headless Service

```bash
cat << EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: mongo
  namespace: cloudacademy
  labels:
    role: db
    env: demo
spec:
  ports:
  - port: 27017
    targetPort: 27017
  clusterIP: None
  selector:
    role: db
EOF
```

![Headless service created](images/image24.png)

Examine the headless service:

![Headless service details](images/image25.png)

### 5.5 Verify DNS Records from the Headless Service

Create a temporary network utils pod and enter a bash session:

```bash
kubectl run --rm utils -it --image praqma/network-multitool -- bash
```

![Utils pod](images/image26.png)

Inside the utils pod, run DNS lookups for each MongoDB pod:

```bash
for i in {0..2}; do nslookup mongo-$i.mongo; done
```

![DNS lookups](images/image27.png)

> ✅ This confirms DNS records are resolving correctly — one per MongoDB pod behind the Headless Service.

Exit the utils container:

```bash
exit
```

Confirm the mongo shell can resolve all 3 headless DNS names:

```bash
for i in {0..2}; do kubectl exec -it mongo-0 -- mongo mongo-$i.mongo \
  --eval "print('mongo-$i.mongo SUCCEEDED\n')"; done
```

![DNS resolution](images/image28.png)

### 5.6 Initialise the MongoDB ReplicaSet

On `mongo-0`, initialise the ReplicaSet and add the secondary nodes:

```bash
cat << EOF | kubectl exec -it mongo-0 -- mongo
rs.initiate();
sleep(2000);
rs.add("mongo-1.mongo:27017");
sleep(2000);
rs.add("mongo-2.mongo:27017");
sleep(2000);
cfg = rs.conf();
cfg.members[0].host = "mongo-0.mongo:27017";
rs.reconfig(cfg, {force: true});
sleep(5000);
EOF
```

> ⏳ Wait 10–15 seconds for this to complete. It ends with the message: `bye`

Confirm the ReplicaSet status (PRIMARY/SECONDARY):

```bash
kubectl exec -it mongo-0 -- mongo --eval "rs.status()" | grep "PRIMARY\|SECONDARY"
```

![ReplicaSet status](images/image29.png)

### 5.7 Seed the Database with Voting App Data

```bash
cat << EOF | kubectl exec -it mongo-0 -- mongo
use langdb;
db.languages.insert({"name" : "csharp", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 5, "compiled" : false, "homepage" : "https://dotnet.microsoft.com/learn/csharp", "download" : "https://dotnet.microsoft.com/download/", "votes" : 0}});
db.languages.insert({"name" : "python", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 3, "script" : false, "homepage" : "https://www.python.org/", "download" : "https://www.python.org/downloads/", "votes" : 0}});
db.languages.insert({"name" : "javascript", "codedetail" : { "usecase" : "web, client-side", "rank" : 7, "script" : false, "homepage" : "https://en.wikipedia.org/wiki/JavaScript", "download" : "n/a", "votes" : 0}});
db.languages.insert({"name" : "go", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 12, "compiled" : true, "homepage" : "https://golang.org", "download" : "https://golang.org/dl/", "votes" : 0}});
db.languages.insert({"name" : "java", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 1, "compiled" : true, "homepage" : "https://www.java.com/en/", "download" : "https://www.java.com/en/download/", "votes" : 0}});
db.languages.insert({"name" : "nodejs", "codedetail" : { "usecase" : "system, web, server-side", "rank" : 20, "script" : false, "homepage" : "https://nodejs.org/en/", "download" : "https://nodejs.org/en/download/", "votes" : 0}});
db.languages.find().pretty();
EOF
```

Verify the data was loaded:

```bash
kubectl exec -it mongo-0 -- mongo langdb --eval "db.languages.find().pretty()"
```

![Seeded data](images/image30.png)

---

## Step 6 – Deploy the API

### 6.1 Create a Secret for MongoDB Credentials

Generate base64 encoded credentials:

```bash
echo -n 'admin' | base64
echo -n 'password' | base64
```

Create the Secret resource:

```bash
cat << EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: mongodb-secret
  namespace: cloudacademy
data:
  username: YWRtaW4=
  password: cGFzc3dvcmQ=
EOF
```

### 6.2 Create the API Deployment

```bash
cat << EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  namespace: cloudacademy
  labels:
    role: api
    env: demo
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 25%
  selector:
    matchLabels:
      role: api
  template:
    metadata:
      labels:
        role: api
    spec:
      containers:
      - name: api
        image: cloudacademydevops/api:v3
        imagePullPolicy: Always
        env:
        - name: MONGO_CONN_STR
          value: mongodb://mongo-0.mongo,mongo-1.mongo,mongo-2.mongo:27017/langdb?replicaSet=rs0
        - name: MONGO_USERNAME
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: username
        - name: MONGO_PASSWORD
          valueFrom:
            secretKeyRef:
              name: mongodb-secret
              key: password
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /ok
            port: 8080
          initialDelaySeconds: 2
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /ok
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
          successThreshold: 1
EOF
```

### 6.3 Expose the API as a LoadBalancer Service

```bash
kubectl expose deploy api \
  --name=api \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080
```

### 6.4 Confirm API Deployment Status

```bash
{
  kubectl rollout status deployment api
  kubectl get pods -l role=api
  kubectl get svc api
}
```

![API deployment status](images/image31.png)

### 6.5 Test the API `/ok` Endpoint

```bash
{
  API_ELB_PUBLIC_FQDN=$(kubectl get svc api -ojsonpath="{.status.loadBalancer.ingress[0].hostname}")
  until nslookup $API_ELB_PUBLIC_FQDN >/dev/null 2>&1; do sleep 2 && echo waiting for DNS to propagate...; done
  curl $API_ELB_PUBLIC_FQDN/ok
  echo
}
```

![API /ok test](images/image32.png)

> ⏳ DNS propagation can take **2–5 minutes** — be patient.

### 6.6 Test the API Language Endpoints

```bash
curl -s $API_ELB_PUBLIC_FQDN/languages | jq .
curl -s $API_ELB_PUBLIC_FQDN/languages/go | jq .
curl -s $API_ELB_PUBLIC_FQDN/languages/java | jq .
curl -s $API_ELB_PUBLIC_FQDN/languages/nodejs | jq .
```

![API language endpoints](images/image33.png)

---

## Step 7 – Deploy the Frontend

### 7.1 Retrieve the API ELB FQDN

```bash
{
  API_ELB_PUBLIC_FQDN=$(kubectl get svc api -ojsonpath="{.status.loadBalancer.ingress[0].hostname}")
  echo API_ELB_PUBLIC_FQDN=$API_ELB_PUBLIC_FQDN
}
```

![API FQDN](images/image34.png)

### 7.2 Create the Frontend Deployment

```bash
cat << EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: cloudacademy
  labels:
    role: frontend
    env: demo
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 25%
  selector:
    matchLabels:
      role: frontend
  template:
    metadata:
      labels:
        role: frontend
    spec:
      containers:
      - name: frontend
        image: cloudacademydevops/frontend:v11
        imagePullPolicy: Always
        env:
        - name: REACT_APP_APIHOSTPORT
          value: $API_ELB_PUBLIC_FQDN
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /ok
            port: 8080
          initialDelaySeconds: 2
          periodSeconds: 5
        readinessProbe:
          httpGet:
            path: /ok
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
          successThreshold: 1
EOF
```

### 7.3 Expose the Frontend as a LoadBalancer Service

```bash
kubectl expose deploy frontend \
  --name=frontend \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080
```

### 7.4 Confirm Frontend Deployment Status

```bash
{
  kubectl rollout status deployment frontend
  kubectl get pods -l role=frontend
  kubectl get svc frontend
}
```

![Frontend deployment status](images/image35.png)

### 7.5 Wait for the Frontend ELB to be Ready

```bash
{
  FRONTEND_ELB_PUBLIC_FQDN=$(kubectl get svc frontend -ojsonpath="{.status.loadBalancer.ingress[0].hostname}")
  until nslookup $FRONTEND_ELB_PUBLIC_FQDN >/dev/null 2>&1; do sleep 2 && echo waiting for DNS to propagate...; done
  curl -I $FRONTEND_ELB_PUBLIC_FQDN
}
```

![Frontend ELB ready](images/image36.png)

> ⏳ DNS propagation can take **2–5 minutes**.

### 7.6 Get the Frontend URL

```bash
echo http://$FRONTEND_ELB_PUBLIC_FQDN
```

![Frontend URL](images/image37.png)

---

## Step 8 – Test the Full Application

1. Copy the URL from the previous step and open it in your browser
2. The voting app will load — click the **+1** buttons to vote for your favourite programming languages

![Voting app running](images/image38.png)

3. Query MongoDB directly to confirm votes are being recorded:

```bash
kubectl exec -it mongo-0 -- mongo langdb --eval "db.languages.find().pretty()"
```

![Votes in MongoDB](images/image39.png)

---

## 🎯 Bonus Challenges

- Use **browser Developer Tools** to inspect the AJAX calls made when voting
- In the **AWS Console**, examine the ELBs created for the Frontend and API Services
- Scale the Frontend deployment up and down:
  ```bash
  kubectl scale deployment frontend --replicas=4
  ```
- Scale the API deployment up and down:
  ```bash
  kubectl scale deployment api --replicas=4
  ```
- Using the mongo shell, examine replicated data on the Secondary nodes:
  ```bash
  kubectl exec -it mongo-1 -- mongo --eval "rs.slaveOk(); db.languages.find().pretty()"
  ```

---

## ✅ Summary

In this lab you deployed a fully containerised, cloud-native voting application on Amazon EKS. You:

- Provisioned a **MongoDB ReplicaSet** using a StatefulSet with persistent storage
- Created a **Headless Service** for stable MongoDB DNS resolution
- Deployed a **Go API** backed by the MongoDB cluster, exposed via an AWS ELB
- Deployed a **React Frontend** connected to the API, exposed via a second AWS ELB
- Tested the full end-to-end application in your browser and verified votes were persisted in MongoDB
