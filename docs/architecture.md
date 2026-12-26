# Architecture

```mermaid
flowchart TD
  TF[Terraform] --> VPC[VPC: 2 zones, 1 NAT gateway]
  VPC --> EKS[EKS cluster]
  EKS --> SYS[2 on-demand system nodes]
  SYS --> KP[Karpenter]
  Pods[Pending pods] --> KP
  KP --> SPOT[Spot nodes, added and removed as needed]
```

## Scale up: Karpenter adds spot nodes

![Scale up](screenshots/scale-up.png)

## Scale down: unused nodes are removed

![Scale down](screenshots/scale-down.png)