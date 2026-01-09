# GitOps Security Access Control

## Module 4: Security and Access Control in ArgoCD

---

## 📘 Project Overview

This project focuses on **securing ArgoCD in a GitOps environment** by implementing **access control, authentication, and auditing mechanisms**. It demonstrates how to protect ArgoCD using industry-standard security practices suitable for **real-world and enterprise deployments**.

The module is structured into three lessons that together form a complete security lifecycle:

* **Authorization (RBAC)**
* **Authentication (OAuth / SSO)**
* **Auditing and Compliance**

---

## 🎯 Learning Objectives

By completing this module, you will be able to:

* Implement Role-Based Access Control (RBAC) in ArgoCD
* Secure ArgoCD access using OAuth and Single Sign-On (SSO)
* Enable audit trails for traceability and compliance
* Apply GitOps security best practices in production scenarios

---

## 🧱 Module Structure

* **Lesson 4.1:** Implementing Role-Based Access Control (RBAC) in ArgoCD
* **Lesson 4.2:** Securing ArgoCD with Authentication Strategies (OAuth, SSO)
* **Lesson 4.3:** Audit Trails and Compliance Strategies in ArgoCD

---

# Lesson 4.1: Implementing Role-Based Access Control (RBAC) in ArgoCD

---

## 1️⃣ RBAC Overview

Role-Based Access Control (RBAC) in ArgoCD is a security mechanism that controls **who can access ArgoCD resources and what actions they are allowed to perform**. RBAC ensures that only authorized users or service accounts can interact with applications and configurations.

RBAC helps to:

* Enforce least-privilege access
* Reduce the risk of unauthorized changes
* Separate responsibilities between teams
* Improve auditability and governance

---

## Roles in ArgoCD

### 🔑 Admin Role

* Full control over ArgoCD
* Create, update, and delete applications
* Manage repositories, clusters, and configurations
* Grant or revoke access to users

### 🛠 Developer Role

* Restricted permissions compared to Admins
* Can manage and deploy assigned applications
* Cannot modify global ArgoCD settings

### 👀 Viewer Role

* Read-only access
* Can view application status and configurations
* Cannot perform changes

---

## 2️⃣ Create RBAC Configuration

In this step, Kubernetes RBAC is configured to define what the ArgoCD server is allowed to do within the cluster.

### Create `argocd-rbac.yaml`

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-cluster-admin
  namespace: argocd
subjects:
  - kind: ServiceAccount
    name: argocd-server
    namespace: argocd
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

---

## RBAC Configuration Explanation

* **apiVersion**: Kubernetes RBAC API version
* **kind**: Resource type (`RoleBinding`)
* **metadata**: Name and namespace of the RoleBinding
* **subjects**: Entity receiving permissions (`argocd-server` ServiceAccount)
* **roleRef**: Referenced role (`cluster-admin`)

⚠️ **Security Note**: `cluster-admin` is suitable for learning or lab environments. In production, always define **custom roles with least-privilege permissions**.

---

## 3️⃣ Apply RBAC Configuration

```bash
kubectl apply -f argocd-rbac.yaml
```

This command creates the RoleBinding based on the configuration provided.

---

## 4️⃣ Verify RBAC Configuration

```bash
kubectl get rolebinding -n argocd
```

If successful, `argocd-cluster-admin` will be listed, confirming that RBAC has been applied correctly.

---

## ✅ Lesson 4.1 Outcome

* RBAC concepts understood
* Kubernetes RBAC configured for ArgoCD
* Authorization controls successfully applied

---

# Lesson 4.2: Securing ArgoCD with Authentication Strategies (OAuth, SSO)

---

## 1️⃣ OAuth Overview

OAuth (Open Authorization) is a framework that allows applications to authenticate users **without exposing credentials**. ArgoCD uses OAuth through **Dex** to integrate with external identity providers.

OAuth enables:

* Single Sign-On (SSO)
* Centralized identity management
* Mapping external users and groups to ArgoCD roles

---

## 2️⃣ Create OAuth Configuration

### Create `argocd-oauth.yaml`

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ArgoCD
metadata:
  name: argocd
spec:
  server:
    route:
      hosts:
        - argocd.example.com
    tls:
      insecureEdgeTerminationPolicy: Redirect
  dex:
    config:
      connectors:
        - type: oidc
          id: oauth
          name: OAuth
          config:
            issuer: https://accounts.google.com
            clientID: <YOUR_GOOGLE_CLIENT_ID>
            clientSecret: <YOUR_GOOGLE_CLIENT_SECRET>
            redirectURI: https://argocd.example.com/auth/callback
```

---

## OAuth Configuration Explanation

* **issuer**: OAuth provider URL
* **clientID / clientSecret**: Credentials from the OAuth provider
* **redirectURI**: Callback URL after successful authentication

---

## 3️⃣ Apply OAuth Configuration

```bash
kubectl apply -f argocd-oauth.yaml
```

Restart the ArgoCD server if required:

```bash
kubectl rollout restart deployment argocd-server -n argocd
```

---

## 4️⃣ Verify OAuth Authentication

1. Open the ArgoCD UI at `https://argocd.example.com`
2. Select **Login via OAuth**
3. Authenticate using the configured provider

Successful login confirms OAuth and SSO are working correctly.

---

## ✅ Lesson 4.2 Outcome

* OAuth authentication enabled
* SSO integrated with ArgoCD
* External identity provider configured

---

# Lesson 4.3: Audit Trails and Compliance Strategies in ArgoCD

---

## 🎯 Lesson Objectives

* Track user and system actions in ArgoCD
* Support security audits and investigations
* Meet compliance and governance requirements

---

## 1️⃣ Audit Logging Overview

Audit logs capture important events such as:

* Application changes
* Sync operations
* Authentication and authorization events
* Configuration updates

---

## 2️⃣ Configure Audit Logging

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ArgoCD
metadata:
  name: argocd
spec:
  server:
    config:
      url: https://argocd.example.com
      logFormat: "text"
```

⚠️ **Best Practice**: Use `json` format in production for easier log aggregation and analysis.

---

## 3️⃣ Compliance Strategies

* Store ArgoCD configuration as code in Git
* Perform regular RBAC and access reviews
* Integrate logs with centralized logging or SIEM tools
* Enforce change control via pull requests

---

## 4️⃣ Verify Audit Logs

```bash
kubectl logs -n argocd <argocd-server-pod-name>
```

Confirm that audit-related events are present in the logs.

---

## ✅ Lesson 4.3 Outcome

* Audit logging enabled
* Compliance strategies applied
* Improved traceability and accountability

---

## 🎉 Module 4 Completion Summary

In this module, you have successfully:

* Implemented RBAC for ArgoCD authorization
* Secured authentication using OAuth and SSO
* Enabled audit trails and compliance controls

This module provides a **production-ready GitOps security foundation** for ArgoCD deployments.

---

🔐 **Module 4 – Security and Access Control in ArgoCD (Finalized)**

---

## Step-by-Step Execution of Project

This section provides a **hands-on execution guide** for implementing RBAC and authentication security in ArgoCD as described in this module.

---

### Prerequisites

Ensure the following are already in place before proceeding:

* A running Kubernetes cluster
* ArgoCD installed in the `argocd` namespace
* `kubectl` configured and connected to the cluster
* Cluster-admin access for initial setup

Verify ArgoCD installation:

```bash
kubectl get pods -n argocd
```

All ArgoCD pods should be in a **Running** state.

---

### Step 1: Understand the Default ArgoCD Access Model

By default:

* ArgoCD uses an **admin** account with full privileges
* No fine-grained access control is enforced

RBAC will be introduced to restrict access based on roles.

---

### Step 2: Create the RBAC Configuration File

Create a file named `argocd-rbac.yaml`:

```bash
nano argocd-rbac.yaml
```

Add the following content:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-cluster-admin
  namespace: argocd
subjects:
  - kind: ServiceAccount
    name: argocd-server
    namespace: argocd
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

Save and exit the file.

---

### Step 3: Apply the RBAC Configuration

Apply the RoleBinding to the cluster:

```bash
kubectl apply -f argocd-rbac.yaml
```

Expected output:

```text
rolebinding.rbac.authorization.k8s.io/argocd-cluster-admin created
```

This grants the ArgoCD server controlled access to cluster resources.

---

### Step 4: Verify the RBAC Configuration

Confirm the RoleBinding was created successfully:

```bash
kubectl get rolebinding -n argocd
```

Describe the binding for detailed inspection:

```bash
kubectl describe rolebinding argocd-cluster-admin -n argocd
```

You should see the `argocd-server` service account bound to the `cluster-admin` role.

---

### Step 5: Validate ArgoCD Application Access

1. Log in to the ArgoCD UI
2. Navigate to **Applications**
3. Confirm ArgoCD can:

   * Sync applications
   * Read cluster resources
   * Deploy manifests

Check ArgoCD server logs if issues occur:

```bash
kubectl logs deployment/argocd-server -n argocd
```

---

### Step 6: Configure OAuth / SSO Authentication (Conceptual)

> ⚠️ OAuth configuration depends on the chosen identity provider (GitHub, Google, Keycloak).

High-level steps:

1. Register ArgoCD as an OAuth application with the provider
2. Obtain:

   * Client ID
   * Client Secret
3. Update the ArgoCD ConfigMap (`argocd-cm`)
4. Restart ArgoCD server

Example (GitHub OAuth – conceptual):

```yaml
data:
  url: https://argocd.example.com
  dex.config: |
    connectors:
    - type: github
      id: github
      name: GitHub
      config:
        clientID: <CLIENT_ID>
        clientSecret: <CLIENT_SECRET>
        orgs:
        - name: my-org
```

---

### Step 7: Restart ArgoCD Components

Apply changes and restart ArgoCD:

```bash
kubectl rollout restart deployment argocd-server -n argocd
kubectl rollout restart deployment argocd-repo-server -n argocd
```

---

### Step 8: Confirm Secure Access

* Verify login via OAuth provider
* Ensure RBAC restrictions apply
* Confirm users only see permitted applications

---
1. Project Directory

![Project Dir](image.png)

2. minikube start and kubectl get

![minkube start](image-1.png)

3. namespace and argocd installation

![namespace and argocd installation](image-2.png)

4. Kubectl get pods

![kubectlget pods](image-3.png)

5. Argocd Dashboard

![Dashboard](image-4.png)

6. Argocd-RBAC.yaml

![Argocd rbac.yaml](image-5.png)

7. Kubectl Apply -f

![kubectl apply -f](image-6.png)

8. Kubectl get rolebinding -n argocd

![rolebinding](image-7.png)

9. Application.Yaml File

![application.yaml](image-8.png)


10. Demo-app

![demo-app](image-9.png)

11. kubectl describe application demo app

![kubectl describe](image-10.png)

12. ArgoCD Application demo-app

![argocd-app](image-11.png)

13. kubectl delete by admin

![delete](image-12.png)

14. kubectl get argocd secrets

![secrets](image-13.png)

15. Viewer patch.yaml file

![viewerpatch.yaml](image-14.png)

16. patch,yaml for developers secret

![patch.yaml](image-15.png)

17. CLI Admin login

![admin login](image-16.png)

18. Temp kubectl

![temp file](image-17.png)

19. ConfigMap configuration

![configMap](image-18.png)

20. ArgoCD-cm.yaml file

![argocd-cm.yaml](image-19.png)

21. Kubectl apply, rollout restart and getcm.yaml

![kubectl apply](image-20.png)

22. Echo -n mypassword123

![echo -n](image-21.png)

23. Argocd account update

![account update](image-22.png)

24. Developer login successfully

![developer login](image-23.png)

25. Viewer login successfully

![viewer login](image-24.png)

26. ArgoCD app sync and Healthy

![argocd app](image-25.png)

27. Permission Denied bdeveloper role

![permission denied](image-26.png)

28. App created and logged in as admin

![app created](image-27.png)

29. Argocd-cm roles config

![argocd-m roles](image-28.png)

30. Argocd get demo-app admin login

![argocd get](image-29.png)

31. argocd sync by developer

![argocd sync](image-30.png)

32. Permission denied developer

![permission denied](image-31.png)

33. Permission denied viewer role

![permission denied](image-32.png)

34. Argocd-OAuth.yaml

![argocd-OAuth.yaml](image-33.png)

35. Google cloud configuration

![google cloud](image-34.png)

36. Application Information

![app info](image-35.png)

37. Google credentials

![google credentials](image-36.png)

38. OAuth client ID

![Oauth client ID](image-37.png)

39. Create Oauth Client ID

![create Oauth client ID](image-38.png)

40. Authuorized Redirect URIs

![Authuorized URIs](image-39.png)

41. Google client ID and client secret created

![client ID](image-40.png)

42. Argocd-cm.yaml updated

![argocd-cm.yaml](image-41.png)

43. argocd-cm.yaml apply -f and restart

![argocd-cm.yaml](image-42.png)

44. argocd app created and logged in

![app created](image-43.png)

45. kubectl logs -n argocd deployment

![argocd logs](image-44.png)




### Summary

successfully:

* Implemented Kubernetes RBAC for ArgoCD
* Secured cluster access
* Prepared ArgoCD for OAuth-based authentication
* Verified access control enforcement

This completes **Module 4: Security and Access Control in ArgoCD**.



