# Zero-Waste EKS Cost Optimizer

An Amazon EKS cluster built with Terraform, where Karpenter adds spot servers when pods need them and removes them when they don't.

## Tech stack

Terraform, AWS (VPC, EKS, EC2 Spot), Karpenter, Kubernetes

## How it saves cost

- Karpenter can use spot instances, which are cheaper than on-demand
- Unused nodes are removed automatically
- One NAT gateway instead of one per zone

## Result

Scaling the demo app to 4 pods added 2 spot nodes:

![Scale up](docs/screenshots/scale-up.png)

Scaling it to 0 removed them:

![Scale down](docs/screenshots/scale-down.png)

See the [architecture diagram](docs/architecture.md).

## Run it

You need Terraform, the AWS CLI (configured) and kubectl. This creates resources that cost money.

```bash
cd terraform
terraform init
terraform apply
aws eks update-kubeconfig --region ap-south-1 --name zero-waste-eks
# needed once per account for spot; an "already been taken" error is fine
aws iam create-service-linked-role --aws-service-name spot.amazonaws.com
cd ..
kubectl apply -f k8s/
kubectl scale deployment demo-app --replicas=4
```

## Clean up

```bash
kubectl delete -f k8s/demo-app.yaml -f k8s/nodepool.yaml
# wait until Karpenter's nodes are gone
kubectl get nodes
cd terraform
terraform destroy
```

## Challenges I solved

- My Free Tier account rejected `t3.medium`, so I switched to `c7i-flex.large` and limited Karpenter to eligible types
- The Karpenter IAM policy exceeded the size limit, fixed with an inline policy
- A leftover KMS alias and log group from an earlier build blocked `apply`

## Next steps

- Prometheus and Grafana for cost per namespace
