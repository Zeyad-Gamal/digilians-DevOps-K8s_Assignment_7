
# 🚀 Kubernetes Scheduling & Pod Management Tasks

## 📌 Overview

This project demonstrates core Kubernetes concepts related to **pod scheduling, node control, and resource management** through hands-on tasks.

Each task explores a different mechanism used by Kubernetes to decide **where and how pods run** inside the cluster.

---

## 📂 Tasks Breakdown

### 🔹 Task 1: nodeName (Manual Scheduling)

* Used `spec.nodeName` to assign a Pod directly to a node
* Bypassed the Kubernetes scheduler completely
* ✅ Pod runs only on the specified node

---

### 🔹 Task 2: nodeSelector (Label-Based Scheduling)

* Added label `env=lab` to node
* Scheduled pod using `nodeSelector`
* Removed label → Pod became **Pending**
* ✅ Demonstrates scheduler dependency on labels

---

### 🔹 Task 3: Taints & Tolerations

* Applied `NoSchedule` → blocked new pods
* Applied `NoExecute` → evicted running pods
* Verified eviction when pod disappeared
* ✅ Shows how nodes repel pods

---

### 🔹 Task 4: Node Affinity

* Used:

  * `requiredDuringScheduling` (hard rule)
  * `preferredDuringScheduling` (soft rule)
* Observed:

  * Pod runs only when label exists (required)
  * Pod stays Pending if label removed
  * Pod still runs with preferred rules
* ✅ Advanced scheduling control

---

### 🔹 Task 5: QoS Classes

Created 3 pods with different priorities:

* 🟢 **Guaranteed**

  * Requests = Limits
  * Highest priority

* 🟡 **Burstable**

  * Requests < Limits
  * Medium priority

* 🔴 **BestEffort**

  * No resource configuration
  * Lowest priority (first to be evicted)

* Verified using:

```bash
kubectl describe pod <pod-name> | grep QoS
```

---

### 🔹 Task 6: DaemonSet

* Created a DaemonSet to run **one pod per node**
* Verified using:

```bash
kubectl get ds
kubectl get pods -o wide
```

* ✅ Used for monitoring/logging agents

---

### 🔹 Task 7: Static Pod

* Created pod via:

```bash
/etc/kubernetes/manifests/
```

* Managed directly by **kubelet**
* Observed:

  * `kubectl delete` → pod comes back
  * Deleting manifest file → pod removed permanently
* ✅ Used for critical system components

---

## 🧠 Key Learnings

* ⚙️ How Kubernetes scheduler makes decisions
* 🔄 Difference between:

  * `nodeName`
  * `nodeSelector`
  * `nodeAffinity`
* 🚫 Taints override scheduling rules
* 📊 QoS affects **eviction priority**
* 🧩 Difference between:

  * Static Pods
  * DaemonSets
  * Normal Pods

---

## 📁 Proof of Work

All command outputs and verifications are stored in:

```bash
k8s_proof.txt
```

---

## ✅ Conclusion

This project provides practical experience with **Kubernetes scheduling mechanisms**, helping understand how pods are placed, managed, and controlled under different conditions.

---