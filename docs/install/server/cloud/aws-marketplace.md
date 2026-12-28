---
title: Install Coder on AWS
description: Install Coder on Amazon EKS with Helm, or launch Coder Community Edition for a proof of concept or a small team from the AWS Marketplace.
---

This guide is for a Coder deployment administrator who installs Coder on Amazon Web Services (AWS).
It covers these options:

- [Install Coder on Amazon EKS](#install-coder-on-amazon-eks) with Helm, on an Amazon Elastic Kubernetes Service (EKS) cluster you already run.
  Use this path when you manage the cluster yourself or need Premium features such as high availability.
- [Launch Coder Community Edition from the AWS Marketplace](#launch-coder-community-edition-from-the-aws-marketplace) for a proof of concept or a small team.
  The listing launches a Coder-provided AWS CloudFormation stack that creates a new EKS cluster and the AWS resources Coder needs.

To run Coder on a single Amazon Elastic Compute Cloud (EC2) instance instead, use the [install script](../../../get-started/index.md#step-2-install-and-start-coder) on any popular Linux distribution.

## Install Coder on Amazon EKS

You need an EKS cluster that meets the [Kubernetes requirements](../kubernetes/index.md#requirements).

1. Install Coder with Helm by following [Install Coder on Kubernetes](../kubernetes/index.md).

   - For the database, use a [managed PostgreSQL service](../kubernetes/index.md#managed-postgresql-recommended) such as Amazon Relational Database Service (RDS) for PostgreSQL.
   - Before you run `helm install`, add the [AWS load balancing settings](../kubernetes/index.md#aws) to your values file to request a Network Load Balancer for Coder.

1. [Create your first template](../../../templates/creating-templates.md#from-a-starter-template).

   To run workspaces as pods in the same cluster, start from the Kubernetes starter template.

If the cluster should have no internet access, also follow [Air-gapped deployments](../../prepare/airgap.md).

## Launch Coder Community Edition from the AWS Marketplace

Use this path for a proof of concept or a small team in an AWS account dedicated to Coder.
A single CloudFormation stack creates every resource, installs Coder, and creates the first admin.
The same stack also upgrades Coder on a stack update and removes everything when you delete it.
To install Coder on a cluster you already run, use [Install Coder on Amazon EKS](#install-coder-on-amazon-eks) instead.

The stack deploys the following architecture:

![Coder Community Edition on Amazon EKS, with CloudFront in front of an internal Network Load Balancer](../../../images/platforms/aws/aws-coder-refarch-v2.png)

- **Network:** a virtual private cloud (VPC) with two private subnets in two Availability Zones and no public subnets.
  Outbound traffic leaves through a regional network address translation (NAT) gateway with one fixed Elastic IP address per zone.
- **Access:** Amazon CloudFront serves Coder over HTTPS.
  CloudFront reaches an internal Network Load Balancer through a CloudFront VPC origin, so the load balancer has no public address.
- **Compute:** an EKS Auto Mode cluster with one node pool for the control plane and one for workspaces, on AMD-based M-family instances.
- **Database:** Amazon Aurora PostgreSQL Serverless v2 with AWS Identity and Access Management (IAM) database authentication.
- **Deployment:** an AWS CodeBuild job that installs Coder with Helm, creates the first admin, and configures [Coder Agents](../../../coder-agents/index.md) with Amazon Bedrock.

For the full design, including IAM roles, node pools, workspace policies, and release history, visit the [stack's README](https://github.com/coder/packages/tree/main/aws-eks).

### Requirements

- An AWS account in which you can create IAM roles, a VPC, an EKS cluster, Aurora, and CloudFront.
  `AdministratorAccess` works for the launch.
  After the launch, scale permissions back to what you need to operate the stack.
- A valid AWS Marketplace payment method in the account, if you leave the Amazon Bedrock options turned on.
  The stack calls Bedrock in `us-east-1` whatever Region it runs in, and Bedrock usage is billed to the account.

The first time an account uses CloudFront VPC origins, CloudFront creates the `AWSServiceRoleForCloudFrontVPCOrigin` service-linked role.

### Launch the listing

Coder publishes the official Coder container image and a CloudFormation template for each listing version.
Search for `Coder Community Edition` in the AWS Marketplace or open the [Coder Community Edition listing](https://aws.amazon.com/marketplace/pp/prodview-34vmflqoi3zo4).

![Coder Community Edition listing on AWS Marketplace](../../../images/platforms/aws/marketplace-ce-2027.png)

1. Select **View purchase options**, then create the zero-cost subscription to Coder Community Edition.

   ![AWS Marketplace subscription to Coder Community Edition](../../../images/platforms/aws/marketplace-sub.png)

1. Select **Launch your software**.
1. Select **EKS** for the launch setup.
1. Choose the Coder version to deploy.
1. Under **Deployment templates**, select the **CloudFormation Template** link.

   ![AWS Marketplace launch options for the EKS setup](../../../images/platforms/aws/marketplace-launch-2027.png)

   The AWS Management Console opens **Create stack** in CloudFormation, in the currently selected Region.

   ![CloudFormation Create stack page for Coder Community Edition](../../../images/platforms/aws/marketplace-stack-2027.png)

1. Select **Next**.
1. Enter the stack parameters.
   Most deployments only set the parameters in this table:

   | Parameter                  | Default               | Description                                                                                                      |
   |----------------------------|-----------------------|------------------------------------------------------------------------------------------------------------------|
   | `CoderAdminEmail`          | None                  | Email address of the first admin. Required.                                                                      |
   | `CoderAdminUsername`       | `admin`               | Username of the first admin.                                                                                     |
   | `CoderVersion`             | The listing's version | Coder version to install.                                                                                        |
   | `EnableBedrockAnthropic`   | `true`                | Adds Anthropic Claude models in Amazon Bedrock to Coder Agents.                                                  |
   | `EnableBedrockOpenAI`      | `true`                | Adds OpenAI GPT models in Amazon Bedrock to Coder Agents.                                                        |
   | `ClusterAdminPrincipalArn` | Empty                 | Amazon Resource Name (ARN) of an IAM role or user that gets EKS cluster admin access for `kubectl`.              |
   | `DatabaseMaxCapacity`      | `16`                  | Maximum Aurora capacity in Aurora capacity units (ACUs).                                                         |
   | `DatabaseHighAvailability` | `false`               | Adds an Aurora reader in the second Availability Zone for automatic failover. Roughly doubles the database cost. |
   | `LogRetentionInDays`       | `30`                  | Retention of the stack's CloudWatch log groups.                                                                  |

   Do not change the parameters in the **Advanced** group.

   ![CloudFormation parameters for Coder Community Edition](../../../images/platforms/aws/marketplace-parm-2027.png)

1. Select **Next**, then follow the prompts to create the stack.

The stack takes 40&nbsp;minutes or less to create.
The CodeBuild job's log is in the log group that the `DeploymentLogs` output names.

### Sign in to Coder

When the stack reaches `CREATE_COMPLETE`, open its **Outputs** tab.

![CloudFormation outputs of the Coder Community Edition stack](../../../images/platforms/aws/marketplace-output-2027.png)

1. Copy the password from the Secrets Manager secret in the `CoderAdminPasswordSecretArn` output.
1. Open the `CoderURL` output.
1. Sign in with the username in the `CoderAdminUsername` output and the password.

You can also read the password with the AWS CLI:

```shell
aws secretsmanager get-secret-value --secret-id <CoderAdminPasswordSecretArn> --query SecretString --output text
```

### Create workspaces

Start from the Kubernetes starter template, and set its namespace to `coder-ws`, the `WorkspaceNamespace` output.
Workspaces in any other namespace fail, because the control plane can only create pods in `coder-ws`.

The stack applies these defaults to every workspace pod in `coder-ws`:

- Pods run as the `coder-ws` service account, with no Kubernetes API token.
- Pods get AWS credentials for the IAM role in the `CoderWorkspaceRoleArn` output, which has no permissions.
  To give workspaces AWS access, attach policies to that role.
- Pods can reach the internet, but not addresses inside the VPC, such as the control plane or the database.
- Pods can't use `hostNetwork`.

To isolate each workspace in its own lightweight virtual machine, set `runtimeClassName: isolated-sandbox` in the template's pod spec.
Learn more in [Amazon EC2 Nitro Sandboxes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nitro-sandboxes.html).

Traffic from Coder and workspaces to the internet comes from the addresses in the `NatGatewayPublicIps` output.
To let workspaces reach services that limit access by IP address, such as a Git host, allow these addresses there.

### Update or delete the stack

- **Upgrade Coder:** update the stack and set `CoderVersion` to a newer version.
  The stack can't downgrade Coder.
- **Use a newer listing version:** update the stack with the listing version's template.
- **Upgrade Kubernetes:** the stack doesn't upgrade the EKS Kubernetes version.
  Upgrade the cluster yourself.
- **Recover from a failed update:** CloudFormation rolls back the stack, but changes the deployment job already made to the cluster stay.
  Fix the cause, then run the same update again.
- **Delete the stack:** deleting the stack removes Coder, the EKS cluster, the workspaces and their volumes, and the network.
  Aurora keeps a final snapshot, and the CloudFront log bucket stays.

Each update that changes the control plane restarts it, which causes about 1&nbsp;minute of downtime.

### Community Edition limits

The stack runs Coder Community Edition:

- One control plane replica, so there's no high availability.
- Built-in provisioners only.
- No Premium features such as workspace proxies or audit logs.

The stack serves Coder on its CloudFront domain and doesn't support a custom domain yet.
Workspace apps that need a wildcard subdomain don't work on that domain.

To move to Premium features, [learn about Coder licensing](../../prepare/licensing.md).
[Contact us](https://coder.com/contact/sales) for more information.

### Learn more

- [IDEs with Coder](../../../workspaces/workspace-access/index.md)
- [Writing custom templates for Coder](../../../templates/index.md)
- [Configure the control plane](../../../admin/setup/index.md)
- [Coder Agents](../../../coder-agents/index.md)
