# Three-Tier Application Deployment on AWS EKS

A three-tier web application (React frontend, Node.js backend, MongoDB database) deployed on Amazon EKS using EC2, ECR, Helm and an Application Load Balancer.

Based on the TrainWithShubham (TWS) Three Tier App Challenge.

## Architecture

```
User -> ALB (Ingress) -> /      -> Frontend (React, port 3000)
                      -> /api   -> Backend (Node.js, port 3500) -> MongoDB
```

![App Screenshot](app.png)

## Tech Stack

- **AWS:** EC2, ECR, EKS, ALB, IAM (IRSA), CloudFormation
- **Containers and orchestration:** Docker, Kubernetes
- **Tools:** eksctl, kubectl, Helm, AWS CLI
- **Application:** React, Node.js, MongoDB

## Deployment Steps

1. Launched an EC2 instance as a management server and installed AWS CLI, kubectl, eksctl, Helm and Docker.
2. Built Docker images for the frontend and backend and pushed them to Amazon ECR.
3. Created the EKS cluster and a managed node group using eksctl.
4. Installed the EKS addons: vpc-cni, kube-proxy and coredns.
5. Created an IAM policy and service account for the AWS Load Balancer Controller and installed it with Helm.
6. Deployed MongoDB, backend and frontend manifests in the `three-tier` namespace.
7. Exposed the app through an ALB Ingress with path-based routing (`/` and `/api`).
8. Verified end to end that tasks added in the UI are stored in MongoDB.

## Challenges and Fixes

| Problem | Root cause | Fix |
|---|---|---|
| Node group creation failed | Instance type was not Free Tier eligible | Listed eligible instance types and used t3.small |
| Nodes stuck in NotReady | EKS addons were missing | Installed vpc-cni, kube-proxy and coredns |
| Ingress had no ADDRESS | Load Balancer Controller IAM policy was outdated (AccessDenied on DescribeListenerAttributes) | Created a new IAM policy version and restarted the controller |
| Frontend could not reach the API | Backend URL used a domain I did not own | Used ALB path-based routing and updated REACT_APP_BACKEND_URL |

## Verification

```bash
kubectl get nodes
kubectl get pods -n three-tier
kubectl get ing -n three-tier
curl http://<ALB-URL>/api/tasks
```

Checked the stored data in MongoDB:

```
use todo
db.tasks.find().pretty()
```

Sample document:

```
{ "_id" : ObjectId("..."), "completed" : false, "task" : "hello", "__v" : 0 }
```

## Screenshots

![Nodes](nodes.png)
![Ingress](ingress.png)
![MongoDB Data](mongo.png)

## Cleanup

To avoid ongoing AWS charges, delete the resources after use:

```bash
kubectl delete ingress mainlb -n three-tier
eksctl delete cluster --name three-tier-cluster --region us-west-2
```

## What I Learned

- Debugging using CloudFormation events, controller logs and EC2 console output instead of retrying blindly
- How IAM roles for service accounts give pods AWS permissions
- How the ALB Ingress Controller creates load balancers from Ingress resources
- Why EKS needs networking addons before nodes become Ready

## Author

**Sourav Tripathi**
GitHub: [souravtripathi25](https://github.com/souravtripathi25)

## Credits

Project idea and application code from the TrainWithShubham Three Tier App Challenge.
