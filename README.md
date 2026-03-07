# HeartGuard -- Hosting, Services & Operations Guide

Everything about where each component lives, how to check its status, how the services interact internally, and how to access/inspect data via Azure CLI and kubectl.

---

## Prerequisites

Before running any command below, log in and set context:

```bash
# Log in to Azure
az login

# Set subscription (Azure for Students)
az account set --subscription 19530db1-c259-4ab7-b5c9-da08b4566702

# Connect kubectl to the AKS cluster
az aks get-credentials --resource-group heartdisease-rg --name heartdisease-aks

# Log in to ACR (needed for pushing/pulling images)
az acr login --name heartdiseaseacr
```

---

## 1. Azure Container Registry (ACR)

**Resource:** `heartdiseaseacr` (heartdiseaseacr.azurecr.io)

ACR is the private Docker image registry. It stores the container images that AKS pulls when creating pods.

### What's stored in ACR

| Repository | Tag | Description |
|------------|-----|-------------|
| backend | v5 | Backend FastAPI app (port 8000), includes frontend static file, ODBC driver, Azure SDKs |
| ml-service | v2 | ML Service FastAPI app (port 8001), includes trained model.pkl, scikit-learn |

### How to see what's in ACR

```bash
# List all repositories (images) in the registry
az acr repository list --name heartdiseaseacr --output table

# List all tags for the backend image
az acr repository show-tags --name heartdiseaseacr --repository backend --output table

# List all tags for the ml-service image
az acr repository show-tags --name heartdiseaseacr --repository ml-service --output table

# Show detailed manifest for a specific image
az acr repository show-manifests --name heartdiseaseacr --repository backend --output table

# Check ACR login server and status
az acr show --name heartdiseaseacr --query "{loginServer:loginServer, status:status, adminUserEnabled:adminUserEnabled}" --output table
```

### How images get into ACR

```bash
# Build the backend image locally
docker build -t heartdiseaseacr.azurecr.io/backend:v5 ./backend

# Push it to ACR
docker push heartdiseaseacr.azurecr.io/backend:v5

# Same for ML service
docker build -t heartdiseaseacr.azurecr.io/ml-service:v2 ./ml-service
docker push heartdiseaseacr.azurecr.io/ml-service:v2
```

### Why ACR doesn't show in the portal resource list

ACR was created via Azure CLI (`az acr create`). It may have been created under a different subscription context or with a portal filter that excludes it. It is fully functional -- AKS pulls images from it using managed identity. You can verify it exists with:

```bash
az acr show --name heartdiseaseacr --output table
```

---

## 2. Azure Kubernetes Service (AKS)

**Resource:** `heartdisease-aks` (East Asia)  
**Resource Group:** `heartdisease-rg`  
**Node Pool:** 1 node (Standard_B2s -- 2 vCPU, 4 GB RAM)

AKS is the container orchestration platform. It runs two pods (backend and ML service) and manages networking, scaling, and health.

### How to check cluster status

```bash
# Cluster info
az aks show --resource-group heartdisease-rg --name heartdisease-aks --query "{name:name, status:provisioningState, kubernetesVersion:kubernetesVersion, nodeCount:agentPoolProfiles[0].count, vmSize:agentPoolProfiles[0].vmSize, location:location}" --output table

# Node status
kubectl get nodes -o wide

# All running pods
kubectl get pods -o wide

# All services (shows external IP)
kubectl get svc

# Detailed pod info (events, resource usage, image pulled)
kubectl describe pod -l app=backend
kubectl describe pod -l app=ml-service
```

### What's running in AKS

| Deployment | Pod Label | Image | Port | Service Type | External Access |
|------------|-----------|-------|------|-------------|----------------|
| backend-deployment | app=backend | heartdiseaseacr.azurecr.io/backend:v5 | 8000 | LoadBalancer (port 80 -> 8000) | Yes -- http://57.158.83.211 |
| ml-deployment | app=ml-service | heartdiseaseacr.azurecr.io/ml-service:v2 | 8001 | ClusterIP (port 8001) | No -- internal only |

The backend is exposed to the internet via a LoadBalancer service on port 80 (mapped to container port 8000). The ML service uses ClusterIP, meaning it's only reachable from inside the cluster -- the backend calls it at `http://ml-service:8001`.

### How to check pod logs

```bash
# Backend logs (shows API requests, email sends, DB errors)
kubectl logs deployment/backend-deployment --tail=100

# ML service logs (shows predictions, retrains)
kubectl logs deployment/ml-deployment --tail=100

# Follow logs in real time
kubectl logs deployment/backend-deployment -f
kubectl logs deployment/ml-deployment -f
```

### How to check resource usage

```bash
# CPU and memory per pod (requires metrics-server)
kubectl top pods

# CPU and memory per node
kubectl top nodes

# Deployment rollout status
kubectl rollout status deployment/backend-deployment
kubectl rollout status deployment/ml-deployment
```

### How to restart a deployment

```bash
kubectl rollout restart deployment backend-deployment
kubectl rollout restart deployment ml-deployment
```

### AKS auto-created resources

When you create an AKS cluster, Azure automatically creates a managed resource group (`MC_heartdisease-rg_heartdisease-aks_eastasia`) containing:

- **VMSS** (Virtual Machine Scale Set) -- the actual compute nodes
- **VNet** (aks-vnet) -- virtual network for pod networking
- **NSG** (Network Security Group) -- firewall rules for the VNet
- **Public IP** -- the 57.158.83.211 address assigned to the LoadBalancer
- **Managed Identity** -- used by AKS to pull images from ACR, manage disks, etc.

These are visible in the portal under the `MC_...` resource group, not under `heartdisease-rg`.

---


### 3.1 User makes a prediction

```
Browser (user clicks "Analyze Risk")
    |
    | POST http://57.158.83.211/api/predict
    | Headers: Authorization: Bearer <jwt_token>
    | Body: { age: 65, cholesterol: 280, blood_pressure: 160, heart_rate: 95 }
    |
    v
[AKS LoadBalancer Service] port 80
    |
    | Routes to backend pod (port 8000)
    |
    v
[Backend Pod - FastAPI]
    |
    |-- 1. Validates JWT token (checks signature, expiry, extracts username)
    |       - If invalid: returns 401
    |
    |-- 2. Sends POST to http://ml-service:8001/predict (internal ClusterIP)
    |       - This stays inside the Kubernetes cluster network
    |       - ML pod receives { age, cholesterol, blood_pressure, heart_rate }
    |       - Runs RandomForestClassifier.predict() on the 4 features
    |       - LabelEncoder converts numeric output to "Low" / "Medium" / "Critical"
    |       - Returns { risk: "Critical" }
    |
    |-- 3. Stores prediction in Azure SQL Database
    |       - pyodbc connection to heartdisease-sql.database.windows.net
    |       - INSERT INTO predictions (age, cholesterol, blood_pressure, heart_rate, prediction, username)
    |
    |-- 4. If risk is Medium or Critical:
    |       - Creates a JSON message with patient data + risk
    |       - Sends to Azure Service Bus queue "riskqueue" via ServiceBusClient SDK
    |       - This is fire-and-forget -- the queue stores the message for downstream consumers
    |
    |-- 5. If risk is Critical:
    |       - Calls Azure Communication Services Email SDK
    |       - Sends HTML email to kapilkannaa@gmail.com
    |       - Sender: DoNotReply@<guid>.azurecomm.net (AzureManaged domain)
    |       - Email contains patient vitals, risk level, timestamp
    |
    |-- 6. Returns response to browser: { risk: "Critical", actions: [...] }
    |
    v
[Browser displays result with color-coded risk badge + recommended actions]
```

### 3.2 Admin retrains the ML model

```
Browser (admin clicks "Retrain Model")
    |
    | POST http://57.158.83.211/api/retrain
    |
    v
[Backend Pod]
    |
    |-- 1. Verifies JWT token and checks role == "admin"
    |
    |-- 2. Downloads the latest CSV from Azure Blob Storage
    |       - BlobServiceClient connects to heartdiseasestorage
    |       - Downloads from container "csvuploads", blob "training_data.csv"
    |       - Reads blob content as a string
    |
    |-- 3. Sends CSV string to ML Service at POST http://ml-service:8001/retrain
    |       - ML service parses CSV with pandas
    |       - Trains a new RandomForestClassifier (100 trees)
    |       - Replaces the model and encoder in memory (global variables)
    |       - Saves updated model.pkl to disk inside the container
    |       - Returns { accuracy: 0.97, samples: 34 }
    |
    |-- 4. Returns accuracy and sample count to frontend
    |
    v
[Frontend shows "Model retrained - Accuracy: 97%"]
```

Note: The retrained model lives in the pod's memory and filesystem. If the pod restarts, it goes back to the original model.pkl baked into the Docker image.

### 3.3 Admin uploads training CSV

```
Browser (admin selects CSV file, clicks "Upload")
    |
    | POST http://57.158.83.211/api/upload-csv (multipart form data)
    |
    v
[Backend Pod]
    |
    |-- 1. Verifies admin JWT
    |-- 2. Reads the uploaded file bytes
    |-- 3. Connects to Azure Blob Storage (heartdiseasestorage)
    |-- 4. Uploads to container "csvuploads" as blob "training_data.csv"
    |       - Overwrites any existing blob with same name
    |-- 5. Returns success message
```

### 3.4 What the Logic App does (currently)

`heartdisease-alerts` is a Logic App that exists in the resource group but has an **empty workflow definition**. It was created with the intent to consume messages from the Service Bus queue and send notifications, but it has not been configured yet. No triggers or actions are defined.

### 3.5 What APIM does (currently)

`heartdisease-apim` is an API Management instance (Consumption tier). It exists but has **no APIs imported**. It could be configured as a gateway in front of the backend with rate limiting, caching, or API key auth, but currently all traffic goes directly to the AKS LoadBalancer IP.

---

## 4. Azure Communication Services (ACS) -- Email

**Communication Service:** `heartdisease-comm`  
**Email Service:** `heartdisease-email`  
**Domain:** AzureManaged (system-generated)

ACS is used only for sending email alerts when a Critical prediction is made. There are no SMS, chat, or voice features used.

### How it works internally

The backend uses the `azure-communication-email` Python SDK. When a Critical prediction occurs:

1. `EmailClient.from_connection_string(ACS_CONN)` creates the client
2. A message dict is built with sender, recipient, subject, HTML body
3. `client.begin_send(message)` starts an async email send operation
4. The SDK returns a poller; `poller.result()` waits for completion
5. Azure internally routes the email through the AzureManaged domain's mail server

### How to check ACS status

```bash
# Show the Communication Service
az communication show --name heartdisease-comm --resource-group heartdisease-rg --output table

# List email services (requires the communication extension)
az communication email show --name heartdisease-email --resource-group heartdisease-rg --output table
```

Viewing sent email logs requires going to Azure Portal > Communication Services > heartdisease-comm > Logs, or querying Log Analytics.

---

## 5. Azure SQL Database

**SQL Server:** `heartdisease-sql.database.windows.net`  
**Database:** `heartdiseasedb`  
**Admin:** `sqladmin`  
**Port:** 1433 (TDS over TCP)

### Tables

**predictions** -- stores every prediction made by any user

| Column | Type | Description |
|--------|------|-------------|
| id | INT (auto) | Primary key |
| age | FLOAT | Patient age |
| cholesterol | FLOAT | Cholesterol level (mg/dL) |
| blood_pressure | FLOAT | Blood pressure (mmHg) |
| heart_rate | FLOAT | Heart rate (bpm) |
| prediction | VARCHAR(20) | Low / Medium / Critical |
| username | VARCHAR(50) | Who made the prediction |
| created_at | DATETIME | Auto-set timestamp |

**users** -- user accounts with hashed passwords

| Column | Type | Description |
|--------|------|-------------|
| id | INT (auto) | Primary key |
| username | VARCHAR(50) | Unique login name |
| password_hash | VARCHAR(255) | SHA-256 hash of password |
| role | VARCHAR(10) | "admin" or "user" |
| created_at | DATETIME | Account creation time |

### How to access the database via CLI

```bash
# Install sqlcmd (if not already installed -- comes with mssql-tools)
# On Windows it's usually at: C:\Program Files\Microsoft SQL Server\...\Tools\Binn\sqlcmd.exe

# Connect to Azure SQL
sqlcmd -S heartdisease-sql.database.windows.net -d heartdiseasedb -U sqladmin -P "HeartDisease@2026!" -N -C

# Once connected, run queries:

# See all tables
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES;
GO

# View predictions
SELECT TOP 10 * FROM predictions ORDER BY created_at DESC;
GO

# Count predictions by risk level
SELECT prediction, COUNT(*) as count FROM predictions GROUP BY prediction;
GO

# View all users (without password hash)
SELECT id, username, role, created_at FROM users;
GO

# Count total predictions
SELECT COUNT(*) as total FROM predictions;
GO
```

### How to access via Azure Portal

1. Go to Azure Portal > SQL databases > heartdiseasedb
2. Click "Query editor (preview)" in the left menu
3. Log in with: `sqladmin` / `HeartDisease@2026!`
4. Run SQL queries directly in the browser

### How to access via Azure CLI + az sql

```bash
# Show SQL server info
az sql server show --name heartdisease-sql --resource-group heartdisease-rg --output table

# Show database info
az sql db show --name heartdiseasedb --server heartdisease-sql --resource-group heartdisease-rg --output table

# List firewall rules
az sql server firewall-rule list --server heartdisease-sql --resource-group heartdisease-rg --output table

# Check current service tier / DTU / size
az sql db show --name heartdiseasedb --server heartdisease-sql --resource-group heartdisease-rg --query "{name:name, status:status, tier:currentSku.tier, capacity:currentSku.capacity, maxSizeBytes:maxSizeBytes}" --output table
```

---

## 6. Azure Blob Storage

**Storage Account:** `heartdiseasestorage`  
**Container:** `csvuploads`

Only used for storing the CSV training data file that the admin uploads.

### How to check what's stored

```bash
# List containers in the storage account
az storage container list --account-name heartdiseasestorage --output table

# List blobs (files) in the csvuploads container
az storage blob list --account-name heartdiseasestorage --container-name csvuploads --output table

# Download a blob to see its contents
az storage blob download --account-name heartdiseasestorage --container-name csvuploads --name training_data.csv --file downloaded_training.csv

# Show storage account properties
az storage account show --name heartdiseasestorage --resource-group heartdisease-rg --query "{name:name, location:location, kind:kind, tier:accessTier, sku:sku.name}" --output table
```

---

## 7. Azure Service Bus

**Namespace:** `heartdiseasebus`  
**Queue:** `riskqueue`

Service Bus holds alert messages for Medium and Critical predictions. Messages sit in the queue until consumed. Currently nothing consumes them -- the Logic App was intended for this but has an empty workflow.

### How to check the queue

```bash
# Show the namespace
az servicebus namespace show --name heartdiseasebus --resource-group heartdisease-rg --output table

# List queues
az servicebus queue list --namespace-name heartdiseasebus --resource-group heartdisease-rg --output table

# Show queue details (message count, dead letter count, size)
az servicebus queue show --name riskqueue --namespace-name heartdiseasebus --resource-group heartdisease-rg --query "{name:name, messageCount:messageCount, deadLetterCount:countDetails.deadLetterMessageCount, sizeInBytes:sizeInBytes, status:status}" --output table

# Peek at messages (read without removing) -- requires azure-servicebus Python SDK or Service Bus Explorer in portal
# In portal: Service Bus namespace > Queues > riskqueue > Service Bus Explorer > Peek
```

### Message format

Each message in the queue is a JSON string like:

```json
{
  "age": 65,
  "cholesterol": 280,
  "blood_pressure": 160,
  "heart_rate": 95,
  "risk": "Critical",
  "timestamp": "2026-03-06T10:30:00"
}
```

---

## 8. Azure Monitor & Log Analytics

**Log Analytics Workspace:** `heartdisease-logs`

Container Insights is enabled on the AKS cluster, which sends container logs, pod metrics, and node metrics to the Log Analytics workspace.

### How to query logs

```bash
# Show workspace info
az monitor log-analytics workspace show --workspace-name heartdisease-logs --resource-group heartdisease-rg --output table

# Run a KQL query to see recent container logs from the backend
az monitor log-analytics query --workspace heartdisease-logs --analytics-query "ContainerLog | where LogEntrySource == 'stdout' | where TimeGenerated > ago(1h) | project TimeGenerated, LogEntry | order by TimeGenerated desc | take 20" --output table

# See pod restarts
az monitor log-analytics query --workspace heartdisease-logs --analytics-query "KubePodInventory | where ClusterName == 'heartdisease-aks' | where RestartCount > 0 | project Name, RestartCount, PodStatus | order by RestartCount desc" --output table
```

In the portal: Azure Portal > Log Analytics workspaces > heartdisease-logs > Logs > run KQL queries.

---

## 9. Where to See Each Service in the Azure Portal

| Service | Where in Portal |
|---------|----------------|
| AKS cluster | Portal > Kubernetes services > heartdisease-aks |
| AKS pods / services | Portal > Kubernetes services > heartdisease-aks > Workloads / Services |
| ACR | Portal > Container registries > heartdiseaseacr (if visible) or use `az acr show` |
| SQL Server | Portal > SQL servers > heartdisease-sql |
| SQL Database | Portal > SQL databases > heartdiseasedb |
| Blob Storage | Portal > Storage accounts > heartdiseasestorage > Containers > csvuploads |
| Service Bus | Portal > Service Bus > heartdiseasebus > Queues > riskqueue |
| Communication Services | Portal > Communication Services > heartdisease-comm |
| Email Services | Portal > Email Communication Services > heartdisease-email |
| Log Analytics | Portal > Log Analytics workspaces > heartdisease-logs |
| APIM | Portal > API Management services > heartdisease-apim |
| Logic App | Portal > Logic Apps > heartdisease-alerts |
| AKS infra (VMSS, VNet, NSG, IP) | Portal > Resource groups > MC_heartdisease-rg_heartdisease-aks_eastasia |

Resources like the VMSS, VNet, NSG, managed identity, and public IP live in the auto-generated `MC_...` resource group, not in `heartdisease-rg`. That's why they appear separately in the portal.

---

## 10. Quick Health Check Commands (Run After az login)

```bash
# --- AKS ---
kubectl get pods                          # Are pods Running?
kubectl get svc                           # What's the external IP?
kubectl logs deployment/backend-deployment --tail=20   # Any errors?
kubectl logs deployment/ml-deployment --tail=20

# --- ACR ---
az acr repository list --name heartdiseaseacr -o table

# --- SQL ---
az sql db show --name heartdiseasedb --server heartdisease-sql -g heartdisease-rg --query "status" -o tsv
# Expected: "Online"

# --- Blob Storage ---
az storage blob list --account-name heartdiseasestorage --container-name csvuploads -o table

# --- Service Bus ---
az servicebus queue show --name riskqueue --namespace-name heartdiseasebus -g heartdisease-rg --query "messageCount" -o tsv

# --- Communication Services ---
az communication show --name heartdisease-comm -g heartdisease-rg --query "provisioningState" -o tsv

# --- APIM ---
az apim show --name heartdisease-apim -g heartdisease-rg --query "provisioningState" -o tsv

# --- Hit the live app ---
curl http://57.158.83.211/health
```

---

## 11. Full Deployment from Scratch

If you need to redeploy everything:

```bash
# 1. Login
az login
az account set --subscription 19530db1-c259-4ab7-b5c9-da08b4566702
az aks get-credentials --resource-group heartdisease-rg --name heartdisease-aks
az acr login --name heartdiseaseacr

# 2. Build and push images
docker build -t heartdiseaseacr.azurecr.io/backend:v5 ./backend
docker push heartdiseaseacr.azurecr.io/backend:v5

docker build -t heartdiseaseacr.azurecr.io/ml-service:v2 ./ml-service
docker push heartdiseaseacr.azurecr.io/ml-service:v2

# 3. Deploy to AKS
kubectl apply -f backend-deployment.yaml
kubectl apply -f ml-deployment.yaml

# 4. Wait for pods to be Running
kubectl get pods -w

# 5. Get external IP (may take 1-2 minutes for LoadBalancer)
kubectl get svc backend-service

# 6. Test
curl http://<EXTERNAL-IP>/health
```

---

## 12. Accessing & Inspecting the Database

The backend uses **Azure SQL Database** (`heartdisease-sql.database.windows.net` / `heartdiseasedb`) via `pyodbc`.

### Connection details

| Setting | Value |
|---|---|
| Server | `heartdisease-sql.database.windows.net` |
| Database | `heartdiseasedb` |
| Username | `sqladmin` |
| Password | `HeartDisease@2026!` |
| Driver | ODBC Driver 18 for SQL Server |

### Option 1 -- Azure Portal (GUI)

1. Portal → SQL databases → `heartdiseasedb`
2. Click **Query editor** in the left menu
3. Login with `sqladmin` / `HeartDisease@2026!`
4. Run any SQL query directly in the browser

### Option 2 -- sqlcmd (local machine)

```bash
# List all tables
sqlcmd -S heartdisease-sql.database.windows.net -d heartdiseasedb -U sqladmin -P "HeartDisease@2026!" -Q "SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES"

# Count predictions
sqlcmd -S heartdisease-sql.database.windows.net -d heartdiseasedb -U sqladmin -P "HeartDisease@2026!" -Q "SELECT COUNT(*) AS total FROM predictions"

# Recent predictions
sqlcmd -S heartdisease-sql.database.windows.net -d heartdiseasedb -U sqladmin -P "HeartDisease@2026!" -Q "SELECT TOP 10 * FROM predictions ORDER BY created_at DESC"

# Count by risk level
sqlcmd -S heartdisease-sql.database.windows.net -d heartdiseasedb -U sqladmin -P "HeartDisease@2026!" -Q "SELECT prediction, COUNT(*) AS count FROM predictions GROUP BY prediction"

# List users
sqlcmd -S heartdisease-sql.database.windows.net -d heartdiseasedb -U sqladmin -P "HeartDisease@2026!" -Q "SELECT id, username, role, created_at FROM users"
```

### Option 3 -- From inside the backend pod (kubectl exec)

```bash
# Get the pod name
kubectl get pods -l app=backend

# Open a shell inside the pod
kubectl exec -it <backend-pod-name> -- /bin/bash

# Inside the pod, query using Python
python3 -c "
import pyodbc, os
conn = pyodbc.connect(os.environ['SQL_CONNECTION_STRING'])
cursor = conn.cursor()
cursor.execute('SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_TYPE=\'BASE TABLE\'')
for row in cursor: print(row)
"
```

### Option 4 -- Via the backend API (easiest)

```powershell
# Login and get token
$token = (Invoke-RestMethod -Uri "http://57.158.83.211/api/login" -Method POST -ContentType "application/json" -Body '{"username":"admin","password":"admin123"}').token

# Get stats (total predictions, risk breakdown)
Invoke-RestMethod -Uri "http://57.158.83.211/api/stats" -Headers @{Authorization="Bearer $token"}

# Get all predictions
Invoke-RestMethod -Uri "http://57.158.83.211/api/predictions" -Headers @{Authorization="Bearer $token"}

# Get all users
Invoke-RestMethod -Uri "http://57.158.83.211/api/users" -Headers @{Authorization="Bearer $token"}
```

### Useful SQL queries reference

```sql
-- List all tables
SELECT TABLE_NAME FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_TYPE='BASE TABLE';

-- Count predictions
SELECT COUNT(*) AS total FROM predictions;

-- Recent 10 predictions
SELECT TOP 10 * FROM predictions ORDER BY created_at DESC;

-- Predictions grouped by risk level
SELECT prediction, COUNT(*) AS count FROM predictions GROUP BY prediction;

-- List all users (without passwords)
SELECT id, username, role, created_at FROM users;

-- Predictions by a specific user
SELECT * FROM predictions WHERE username = 'admin' ORDER BY created_at DESC;

-- Check database size
SELECT DB_NAME() AS database_name,
       SUM(size * 8 / 1024) AS size_mb
FROM sys.database_files;
```
