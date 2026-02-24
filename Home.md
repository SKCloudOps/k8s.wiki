 **Kubernetes request flow** directly under the intro section. It covers the end-to-end flow from `kubectl apply` to a running pod:

1. **kubectl apply** — Sends YAML to API Server (auth → RBAC → admission controllers)
2. **API Server** — Validates and writes desired state to etcd; components watch via the API
3. **Controller Manager** — ReplicaSet controller creates the Pod (node not yet assigned)
4. **Scheduler** — Filter → Score → Bind; sets `spec.nodeName`
5. **kubelet** — Watches for assigned pods, uses CRI to pull image and run containers
6. **CNI** — Assigns pod IP; kube-proxy updates iptables/IPVS for Services
7. **Pod Running** — Controllers keep actual state aligned with desired state


***

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/1b80d578-a286-48a0-b4c6-aa406c43eeaa" />





- **Multiple pods** – several pods shown across worker nodes  
- **Cluster layout** – Control Plane (API Server, etcd, Scheduler, Controller Manager) and Worker Nodes  
- **Enterprise style** – blue/gray palette, clean layout, labeled components, and network connections  

The image now presents an enterprise-style cluster with pods distributed across nodes.


<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/2d028a84-97fd-4e59-901b-800a31bb632b" />



***


Done. **k8s-request-flow.png** is updated with:

- **Full workflow** – all 8 steps: kubectl apply → API Server → etcd → Controller Manager → Scheduler → kubelet → CNI/kube-proxy → Pod running
- **Multiple pods** – several pods shown on worker nodes
- **Enterprise layout** – Control Plane, worker nodes, and cluster view
- **Step-by-step flow** – numbered steps and arrows between them


<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/269fe0cd-ebbf-4539-a929-39e10f7a342a" />


***

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/bccf8881-8c0c-4fb1-a7f1-eeb49f4f8d07" />

Regenerated with a readability-first design.

What changed:
- Larger text and cleaner spacing
- Shorter labels per step
- Strong section grouping (`Control Plane` vs `Worker Nodes`)
- Clear arrows and outcome banner
- Multiple pods shown across nodes

If you want, I can do one more pass with **dark theme** to match your site style.