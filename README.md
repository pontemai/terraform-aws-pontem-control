# Install Pontem in your AWS account

This guide is for a platform engineer starting with an AWS account that has no
Pontem resources. It ends when the first admin can sign in and see their
organization. You do not need access to Pontem's application source.

Terraform creates the AWS resources and outputs `helm_values` for the Helm
install below.

## What it creates

- By default, a dedicated VPC with public and private subnets in two availability
  zones, NAT egress, and an S3 gateway endpoint for every private subnet. You can
  also supply an existing VPC and subnets.
- An EKS Auto Mode cluster.
- A private, Multi-AZ RDS Postgres instance.
- Secrets Manager secrets for the database password, device JWT signing key, and device secret pepper.
- CloudWatch log groups for EKS and RDS, plus VPC Flow Logs for a managed VPC.
- An ACM certificate for `app_domain_name` and, when requested, a Route53 hosted
  zone.
- EKS Pod Identity roles for the control-plane pods and External Secrets
  Operator. The control-plane role can list cluster-daemon versions in Pontem's
  distribution registry, so admins can upgrade their clusters from the control
  plane.
- When either Route53 option is set, an ExternalDNS Pod Identity role limited to
  that hosted zone and `app_domain_name`.
- With `enable_telemetry_relay`, a Pod Identity association that lets the
  telemetry relay use the device telemetry writer role.

The Helm release installs External Secrets Operator, creates the application
Secret from the three Secrets Manager secrets, and creates the `alb` IngressClass.
When either Route53 option is set, it also installs ExternalDNS for the
application hostname. With `enable_registry_proxy`, it also runs the registry
proxy; see [Turn on the registry proxy](#turn-on-the-registry-proxy). With
`enable_telemetry_relay`, it also runs the telemetry relay; see
[Turn on the telemetry relay](#turn-on-the-telemetry-relay).

## Limits

- Tenant file endpoints return 503.
- Membership invite emails require a `RESEND_API_KEY` key in the application
  Secret.

## Before you start

- Terraform >= 1.11.4.
- Git, AWS CLI, and kubectl. Helm >= 3.17.
- AWS credentials that can create the resources listed above. Keep the IAM role
  or user ARN behind those credentials; you will grant it access to Kubernetes.
- A region that offers EKS Auto Mode.
- A hostname for the control plane and access to its DNS. You can use an existing
  Route53 hosted zone, have this module create one, or manage the records
  yourself.
- An OIDC issuer, API audience, and public SPA client ID. The issuer must be an
  HTTPS URL with no port, query, or fragment; path-bearing issuers such as Okta
  custom authorization servers are supported. Allow
  `https://<your-hostname>/admin/` as both a sign-in and sign-out redirect URI.
  Allow `https://<your-hostname>` as a web origin. The provider must issue
  refresh tokens for `offline_access`. In Auth0, enable **Allow Offline Access**
  on the API and the **Refresh Token** grant on the SPA application.
- Optional, for `pontem login --device`: a native-app client (a public client
  with no secret). Enable the device authorization grant and refresh tokens for
  `offline_access`, and pass its ID as `oidc_cli_client_id`. In Auth0, create a
  **Native** application, enable the **Device Code** and **Refresh Token** grants
  under Advanced Settings → Grant Types, and keep **Allow Offline Access** on the
  API. Without it the CLI signs in with an API key only.
- From Pontem: read access to this module, a released module version, access to
  the distribution ECR registry, and a released chart version.
- Managed packages are optional. To enable them, Pontem supplies `wif_audience`
  and a managed package Helm values file after the first Terraform apply.

Confirm which AWS identity is active before you configure the module:

```bash
aws sts get-caller-identity
```

If this prints an `arn:aws:sts::...:assumed-role/...` ARN, use the matching
`arn:aws:iam::...:role/...` ARN in `cluster_admin_principal_arns`.

## Configure Terraform

Copy all files from [`examples/complete`](examples/complete) into a new Terraform
root module. The example includes the AWS provider and the root outputs used by
the commands below. In the copied `main.tf`, replace the local module block with:

```hcl
module "pontem_control" {
  source = "github.com/pontemai/terraform-aws-pontem-control?ref=<module-version-from-pontem>"

  app_domain_name = "pontem.example.com"

  cluster_admin_principal_arns = [
    "arn:aws:iam::123456789012:role/YourAdminRole",
  ]
  cluster_endpoint_public_access_cidrs = [
    "203.0.113.0/24",
  ]

  oidc_issuer    = "https://example.us.auth0.com/"
  oidc_audience  = "https://pontem.example.com"
  oidc_client_id = "YourOidcSpaClientId"

  # Optional: enables `pontem login --device`.
  oidc_cli_client_id = "YourOidcNativeClientId"

  # Optional: enables automatic ACM validation and application DNS.
  route53_zone_id = "Z0123456789ABCDEFGHIJ"
}
```

To create a hosted zone, omit `route53_zone_id` and set
`create_route53_zone = true`. This requires the two-step apply below.

Keep this root output from the complete example so the deploy command can read
the new zone's name servers:

```hcl
output "route53_name_servers" {
  description = "Name servers for a hosted zone created by the module."
  value       = module.pontem_control.route53_name_servers
}
```

Use the module version Pontem gives you. Do not source the `develop` branch.

Terraform plans and state do not contain the generated database password,
device JWT signing key, or device secret pepper. Raising a secret-version input rotates that secret;
database rotation needs a pod rollout, and signing-key rotation invalidates
active device JWTs.

### Use an existing VPC

To create a stack in an existing VPC, add these inputs to the module block above:

```hcl
  vpc_id             = "vpc-0123456789abcdef0"
  private_subnet_ids = ["subnet-00000000000000001", "subnet-00000000000000002"]
  public_subnet_ids  = ["subnet-00000000000000003", "subnet-00000000000000004"]
```

EKS and RDS use the private subnets. The internet-facing ALB uses the public
subnets. For a private ALB, set `alb_scheme = "internal"` and omit
`public_subnet_ids`; the ALB then uses `private_subnet_ids`. Browsers and devices
need private connectivity to reach an internal ALB.

All supplied subnets must belong to `vpc_id` in the provider's region. Private
subnets must span at least two standard availability zones, as required by
[EKS](https://docs.aws.amazon.com/eks/latest/userguide/network-reqs.html).
[ALB subnets](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#subnets-load-balancer)
must include exactly one subnet per AZ, in at least two AZs. IDs must be distinct and
private/public lists must not overlap. The VPC must enable DNS support and DNS
hostnames. The VPC ID and subnet list lengths must be known at plan time;
individual subnet IDs can resolve during apply.

You retain ownership of the VPC, subnets, routes, NAT and internet gateways,
default security group, tags, and VPC Flow Logs. This module does not change
those resources. `vpc_cidr`, `availability_zone_count`, `single_nat_gateway`, and
`enable_vpc_flow_logs` configure only a managed VPC and are ignored here.
The module still creates its RDS security group, and EKS Auto Mode manages
cluster/node security groups. Existing-VPC mode does not accept custom workload
security groups.

Your network must provide:

- Private-subnet connectivity for EKS nodes and pods to AWS APIs, image
  registries, and configured external services, including your OIDC provider
  and any enabled managed-package services. Supply NAT or the required private
  connectivity; this module adds no VPC endpoints or egress allowlist.
- An internet-gateway route from public subnets for an internet-facing ALB.
- Routing and network ACLs that allow cluster traffic, ALB-to-pod traffic, and
  pod-to-RDS traffic. Subnets need capacity for control-plane ENIs, nodes, pods,
  and load balancers.
- The [EKS Auto Mode subnet tags](https://docs.aws.amazon.com/eks/latest/userguide/tag-subnets-auto.html):
  `kubernetes.io/role/elb = "1"` on public subnets and
  `kubernetes.io/role/internal-elb = "1"` on private subnets. You manage these
  tags; supplying subnet IDs does not add them.

Existing-VPC deployments require a chart version supporting `awsTurnkey.subnetIds`.

### S3 routing and transfer costs

In a managed VPC, same-region S3 traffic from every private subnet uses the S3
gateway endpoint in both NAT modes. NAT default routes remain for other traffic.
The endpoint uses AWS's default Full Access policy; IAM and bucket policies still
control authorization. It adds no bucket allowlist that could exclude AWS-owned
[ECR layer buckets](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html).
ECR API and manifest requests still need NAT or separately managed ECR interface
endpoints. No hostname, certificate, or chart update is needed for this routing.

For an existing VPC, you own the endpoint and its associations. To bypass NAT,
associate a same-region S3 gateway endpoint with every route table serving the
supplied private subnets. Its policy must permit the required artifact operations
and `s3:GetObject` on `arn:aws:s3:::prod-<region>-starport-layer-bucket/*` for ECR.
DNS must resolve regional S3 names correctly; security groups must allow HTTPS
to S3, and network ACLs must allow requests and return traffic. See
[S3 gateway prerequisites](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html).

[Gateway endpoints have no hourly or processing charge](https://aws.amazon.com/vpc/pricing/).
Cross-region S3 traffic does not use this endpoint and can still incur NAT
processing and regional data-transfer charges; NAT hourly charges also remain.
For traffic served through an ALB, the
[US East (N. Virginia) pricing example](https://aws.amazon.com/elasticloadbalancing/pricing/)
is approximately **$0.008 per GB processed** when bytes dominate the LCU dimensions
and targets are EC2 instances, containers, or IP addresses (1 GB/hour per LCU at
$0.008/LCU-hour). This excludes the ALB hourly charge, data transfer, and any extra
ALB hop. Other LCU dimensions or regional prices can change the bill.

### Upgrade or roll back S3 routing

Before upgrading a managed VPC, check bucket and identity policies that depend on
the NAT public IP (`aws:SourceIp`). Endpoint requests use private source addresses;
preserve the intended access with endpoint-compatible conditions such as
`aws:SourceVpce` or `aws:VpcSourceIp`, while retaining the NAT path for recovery.
Route changes disconnect existing S3 TCP sessions, so drain critical transfers
or verify reconnect/retry behavior before changing associations.

Validate the upgrade in a controlled test installation:

1. Record the module/provider versions, private route tables, and successful
   artifact downloads, uncached ECR image pulls, and non-S3 egress on the old version.
2. Pin the new module revision and inspect `terraform plan`. For this change alone,
   expect one S3 endpoint associated with all private route tables, with no VPC,
   subnet, workload replacement, or NAT default-route removal. A supplied-VPC
   installation should have no networking changes. Stop on unexpected changes.
3. Apply the reviewed plan. Verify each private table's regional S3 prefix-list
   route targets the endpoint and its default route still targets NAT. Repeat
   the downloads, uncached pulls, and non-S3 checks; record any interrupted
   transfers and successful retries.
4. For rollback, pin the previous module revision, review the plan to remove
   only the endpoint and its associations, then apply. Repeat the route and
   access checks through NAT, allowing for the same connection interruption.

Keep deployment on hold if policy compatibility or recovery cannot be demonstrated.

## Deploy

### 1. Apply Terraform

```bash
terraform init
```

If `create_route53_zone = true`, create the zone first:

```bash
terraform apply -target=module.pontem_control.aws_route53_zone.this
terraform output route53_name_servers
```

Delegate `app_domain_name` to those servers in its parent DNS zone or at its
registrar. Wait until `dig NS <app_domain_name>` shows them.

Run the full apply:

```bash
terraform apply
```

When either Route53 option is set, Terraform creates the validation record and
waits for the certificate.

If both Route53 inputs are unset, create the returned DNS validation record:

```bash
terraform output acm_validation_records
```

Then wait for the certificate to become `ISSUED` before installing the chart:

```bash
aws acm describe-certificate \
  --certificate-arn "$(terraform output -raw acm_certificate_arn)" \
  --query 'Certificate.Status'
```

### 2. Optional: Enable managed package access

Skip this step if you do not use Pontem-managed packages.

Send these values to Pontem:

```bash
terraform output -raw aws_account_id
terraform output -raw cp_runtime_assumed_role_arn
```

Pontem will return a WIF audience and `managed-sync-values.yaml`. Add the
audience to the module configuration:

```hcl
module "pontem_control" {
  # ...

  wif_audience = "//iam.googleapis.com/projects/..."
}
```

Apply the change:

```bash
terraform apply
```

### 3. Connect kubectl to the cluster

```bash
$(terraform output -raw update_kubeconfig_command)
kubectl get namespaces
```

If this returns `Unauthorized`, confirm that the active IAM role or user ARN is
listed in `cluster_admin_principal_arns`.

To leave only the private API endpoint on, set
`cluster_endpoint_public_access = false`. The private endpoint is reachable
only from inside the VPC, and this module creates no bastion or VPN, so first
set up another way in, such as a Tailscale operator proxy or a bastion you run.
Turning the public endpoint off while your only access is through it locks
`kubectl` out. While it is off,
`cluster_endpoint_public_access_cidrs` is ignored and may be empty.

### 4. Install the Helm chart

The second `--values` file is needed only when managed packages are enabled.
Omit that line if you skipped step 2.

```bash
terraform output -raw helm_values > values.yaml

aws ecr get-login-password --region us-east-1 \
  | helm registry login --username AWS --password-stdin \
      415039713698.dkr.ecr.us-east-1.amazonaws.com

helm upgrade --install pontem-control \
  oci://415039713698.dkr.ecr.us-east-1.amazonaws.com/pontem/charts/pontem-control \
  --version "<version-from-pontem>" \
  --namespace "$(terraform output -raw namespace)" \
  --create-namespace \
  --values values.yaml \
  --values managed-sync-values.yaml \
  --wait --timeout 10m
```

Use a chart release that supports `selfHosted`. This module sets
`selfHosted: true` in the generated Helm values.

The chart version selects the matching control-plane and admin image tags.
`--wait` covers controller and application workload readiness. ALB provisioning,
DNS propagation, HTTP health, and browser sign-in complete afterward.

### 5. Create the first organization

A new database has no organization or admin. After the Helm command completes,
create both from the API pod:

```bash
kubectl exec deploy/pontem-control-api \
  --namespace "$(terraform output -raw namespace)" \
  -c api -- \
  python -m pontem_control.scripts.bootstrap_tenant \
  --tenant-name "<organization-name>" \
  --slug "<organization-slug>" \
  --extra-admin "<admin-email>" \
  --no-gcp-binding
```

Repeat `--extra-admin` to add more admins. The command creates or reuses the
organization and is safe to run again. It does not send email. Each pending
admin invite is claimed when that email address first signs in through OIDC.
`--no-gcp-binding` is required for this AWS install.

### 6. Verify the deployment

```bash
kubectl get externalsecret pontem-control \
  --namespace "$(terraform output -raw namespace)"
kubectl get ingress \
  --namespace "$(terraform output -raw namespace)"
```

The ExternalSecret should report `SecretSynced`. Wait for the Ingress to show an
address.

When either Route53 option is set, ExternalDNS creates the application record
and its TXT ownership record. Otherwise, create a DNS record for
`app_domain_name` pointing to the Ingress address.

After DNS resolves:

```bash
curl "$(terraform output -raw app_url)/health"
```

Open `https://<your-hostname>/admin/` in a browser and sign in with an email
passed to `--extra-admin`. The organization should appear after sign-in. This
checks the admin container and OIDC configuration, which the API health endpoint
does not.

### 7. Optional: Select managed packages

Open **Settings** in the admin app. Under **Package policy**, select **stable**.
Leave **Restrict to specific packages** off to sync every stable package, or
turn it on and list the packages to admit. Select **Save**, then **Sync now**.

To connect the first device, open the in-product docs and follow **Tutorial:
Onboard a Device**.

### 8. Optional: Enable Workflows and Trusted Keys

Open **Settings → Features** and turn on **Workflow** or **Trusted Keys** for
your organization. Your account needs permission to manage tenant settings
(`settings:write`); the Admin role includes it. Both features start disabled.

## Maintenance

**Upgrade Kubernetes.** Raise `kubernetes_version` and apply. EKS may
automatically move a cluster beyond the configured version after standard support
ends. Check the running version with:

```bash
aws eks describe-cluster --name "$(terraform output -raw cluster_name)" \
  --query 'cluster.version'
```

**Change the hostname or Route53 setup.** Changes to `app_domain_name`,
`route53_zone_id`, or `create_route53_zone` — including turning either of the
last two off — require this order:

1. Delete only the chart-owned Ingress before applying the Terraform change,
   while any current ExternalDNS controller and IAM role are still active:

   ```bash
   kubectl delete ingress pontem-control \
     --namespace "$(terraform output -raw namespace)"
   ```

2. If either Route53 option is set, wait until the old application and TXT
   ownership records are gone. Otherwise, remove the old manual application and
   certificate-validation records.
3. If the current zone was created by this module, remove its delegation NS
   records from the parent zone, or replace its name servers at the registrar for
   an apex domain. Then set `create_route53_zone = false` with
   `route53_zone_id = null` and apply before changing the hostname or selecting
   another zone.
4. Change the inputs. For a new module-created zone, follow the two-step apply in
   Deploy step 1. Otherwise, run `terraform apply`; if both Route53 inputs are
   unset, create the certificate-validation record from Deploy step 1.
5. Regenerate `values.yaml` and run the pinned Helm command in Deploy step 4.
   Helm recreates `ingress/pontem-control`. If the new configuration has no
   hosted zone, create the manual application record after the Ingress has an
   address, as described in Deploy step 6.

**Changes that can destroy data.** Changing `name_prefix` replaces
the cluster and database. Changing `db_name` or `db_user` replaces the database.
When the module manages the VPC, changing `vpc_cidr` requires replacing the
managed VPC and subnets.

**Replace the device JWT signing key.** Replacing it invalidates enrolled-device
JWTs; those devices must re-enroll.

### Configure and rotate the device secret pepper

Two ways to configure it:

- **Use a secret you already own** — set `existing_device_secret_pepper_secret_arn`
  to its full ARN. You own the value and its rotation, and
  `device_secret_pepper_version` has no effect.
- **Let the module create one** — leave that input unset. The module creates
  `<name_prefix>-device-secret-pepper`; raise `device_secret_pepper_version` to
  rotate it.

Either way, only the secret's name reaches `helm_values` and
`device_secret_pepper_secret_name` — never the value.

An existing secret must live in the same AWS account and region as your provider,
and its name must not start with `tenant-` or `registry-tenant-` — the
control-plane pods can read and overwrite every secret under those two prefixes.
Give its full ARN, including the six-character suffix. Its current value must be
standard base64 of exactly 32 bytes. Terraform reads the secret's metadata,
never its value. The Terraform identity needs `secretsmanager:DescribeSecret` on
the ARN. If the secret uses a customer-managed KMS key, grant `kms:Decrypt` to
`arn:aws:iam::<account>:role/<name_prefix>-external-secrets` before deploying —
the module adds no [KMS grant](https://docs.aws.amazon.com/secretsmanager/latest/userguide/security-encryption.html).

**Pointing `existing_device_secret_pepper_secret_arn` at a pepper this module
already manages plans deletion of that secret and its version.** Stop if the plan
proposes either deletion. Handing the secret over means taking both resources out
of this module's state without deleting them — a separate reviewed change this
module does not perform.

Deploy with the module and chart versions Pontem supplies. The chart finds the
pepper through the Helm value `awsTurnkey.deviceSecretPepperSecretName`, which
the generated `values.yaml` sets for you.

1. Run `terraform plan`. Adding the pepper creates its secret and version and
   extends the External Secrets read policy; the database password and signing
   key must not be replaced or rotated.
2. After the apply, regenerate `values.yaml` and run the pinned Helm command in
   Deploy step 4. If you keep your own values file, set
   `awsTurnkey.deviceSecretPepperSecretName` in it yourself; if you call
   `modules/chart_values` directly, supply its `device_secret_pepper_secret_name`
   input.
3. Check that the ExternalSecret reports `SecretSynced`, each API replica reports
   `device secret pepper: configured` with a file source, and an enrolled device
   receives managed secrets — API health alone does not prove delivery.

Rotating a generated pepper — raise `device_secret_pepper_version`, leaving the
database and signing-key version inputs alone — reaches devices within about an
hour, without restarting API pods. Match the API's
`device secret pepper rotated: <old> -> <new>` log against the device's
`Adopted secret pepper <new>`; offline devices adopt it after reconnecting. For
how devices use the pepper and what a rotation re-encrypts, see Secrets → The
pepper in the Pontem documentation for your deployment.

### Turn on the registry proxy

The registry proxy lets devices pull private ECR images through
`app_domain_name` instead of reaching ECR directly.

It needs pontem-control chart release `v0.38.0` or newer. With an older release,
the Helm upgrade fails the chart's values-schema check and changes nothing.

If the proxy is already on, move to that chart release in the same Helm upgrade
that applies this module version. To roll back, pin the previous module and
chart releases together.

Turning it on adds image and file download routes on `app_domain_name`, served
by a new proxy deployment.

1. Add `enable_registry_proxy = true` to the `module "pontem_control"` block,
   then run `terraform apply`.

   ```hcl
   module "pontem_control" {
     # ...existing arguments...

     enable_registry_proxy = true
   }
   ```

2. Regenerate `values.yaml` and run the pinned Helm command in Deploy step 4,
   with a chart release `v0.38.2` or newer, which step 3 needs to create
   proxied registries.
3. After the upgrade finishes, create the proxied registries. Do this before
   publishing package versions that use them.

To turn it off, set `enable_registry_proxy = false` and upgrade the same way.
Devices can then no longer pull images from proxied registries.

#### Use the proxy in a Compose package

Create the proxied registry before publishing package versions that use it.
Creating a proxied registry needs Pontem CLI `v0.55.6` or newer and a
pontem-control chart release `v0.38.2` or newer. Sign in with the Pontem CLI
and run the following with your organization slug and ECR host and region. Use
an `aws-creds.json` file with `access_key_id` and `secret_access_key` for an IAM
identity that can pull the images.

Set `--host` to your ECR registry host.

```bash
pontem registry create private-ecr-proxy --kind ecr-static --proxied \
  --tenant "<organization-slug>" \
  --host 123456789012.dkr.ecr.us-east-1.amazonaws.com \
  --region us-east-1 --from-file ./aws-creds.json
```

For a Compose package, edit each affected `services.<service>.image` in the
Compose file. Replace the ECR hostname with
`<app_domain_name>/pontem/<registry-id>`, the prefix the command printed. Keep
the repository path and the image tag or digest.

```diff
 services:
   web:
-    image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/apps/web:1.2.3
+    image: pontem.example.com/pontem/private-ecr-proxy/apps/web:1.2.3
```

Publish a new version with the updated Compose file and the same `package_id`
in `version.yaml`. Pontem matches the proxied registry from the image reference
at publish time. Previously published versions still use their original image
references.

```bash
pontem package publish -f version.yaml --compose-file ./docker-compose.yml \
  --tenant "<organization-slug>"
```

Install the new version on an enrolled device that has never pulled that image
and check that the package becomes Healthy.

### Turn on the telemetry relay

The telemetry relay accepts device logs at
`https://<app_domain_name>/pontem/telemetry/v1/logs` and writes them to the
device log group. Turning it on does not change where devices send logs:
devices keep sending them straight to CloudWatch until their log collector is
configured to use the relay.

It needs a pontem-control chart release newer than `v0.37.0`. With `v0.37.0` or
older, the Helm upgrade fails the chart's values-schema check and changes
nothing.

Turning it on adds a `/pontem/telemetry/` route on `app_domain_name`, served by
a new relay deployment that uses the device telemetry writer role.

1. Add `enable_telemetry_relay = true` to the `module "pontem_control"` block,
   then run `terraform apply`.

   ```hcl
   module "pontem_control" {
     # ...existing arguments...

     enable_telemetry_relay = true
   }
   ```

2. Regenerate `values.yaml` and run the pinned Helm command in Deploy step 4,
   with a chart release newer than `v0.37.0`.

To turn it off, set `enable_telemetry_relay = false` and upgrade the same way.
Devices that send logs through the relay can then no longer deliver them.

## Troubleshooting

**The ExternalSecret does not report `SecretSynced`.** Confirm the release uses
the namespace from `terraform output -raw namespace`; the External Secrets
Operator Pod Identity association is bound to that namespace and the
`external-secrets` ServiceAccount.

**The Ingress never gets an address.** Confirm the ACM certificate is `ISSUED`.

**The admin UI is blank.** Inspect the browser console and the rendered config:

```bash
kubectl exec --namespace "$(terraform output -raw namespace)" \
  deploy/pontem-control-admin -- \
  cat /usr/share/nginx/html/admin/config.js
```

**Sign-in succeeds but no organization appears.** Run Deploy step 5 with the
same email address returned by the OIDC provider, then reload the admin UI.

**The site returns 502 while pods are ready.** The ALB target groups use `/health`
for the API and `/healthz` for the admin service.

**Tenant secret operations return 500 with `AccessDenied`.** The chart namespace
must match the Pod Identity associations in `namespace`; the API and worker use
ServiceAccounts named `api` and `worker`.

**Pods cannot reach the database.** The database admits connections only from the
EKS cluster security group.

## Remove the deployment

Delete the Ingress while ExternalDNS is still running:

```bash
kubectl delete ingress pontem-control \
  --namespace "$(terraform output -raw namespace)"
```

When either Route53 option is set, wait until the application record and its TXT
ownership record are gone. If `create_route53_zone = true`, also remove its
delegation NS records from the parent zone, or replace its name servers at the
registrar for an apex domain. If neither option is set, remove the manual DNS
record. Then uninstall Helm:

```bash
helm uninstall pontem-control \
  --namespace "$(terraform output -raw namespace)" \
  --wait
```

Set `cluster_deletion_protection = false` and `db_deletion_protection = false`,
apply those changes, then destroy Terraform:

```bash
terraform apply
terraform destroy
```

RDS takes a final snapshot named `<name_prefix>-final`. A later destroy using the
same name fails until that snapshot is renamed or deleted. Secrets Manager keeps
deleted names reserved for `secret_recovery_window_days`; use `0` for stacks that
must be recreated immediately.

## Development

```bash
make check   # fmt, validate, tflint, terraform-docs drift, tests
make test    # terraform test only
make docs    # regenerate the input/output tables in these READMEs
```

Contributing requires Terraform 1.11.4 or newer.

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
| ---- | ------- |
| terraform | >= 1.11.4 |
| aws | >= 6.45.0, < 7.0.0 |
| random | ~> 3.9 |

## Providers

| Name | Version |
| ---- | ------- |
| aws | >= 6.45.0, < 7.0.0 |

## Resources

| Name | Type |
| ---- | ---- |
| [aws_acm_certificate.app](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/acm_certificate) | resource |
| [aws_acm_certificate_validation.app](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/acm_certificate_validation) | resource |
| [aws_cloudwatch_log_group.cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_cloudwatch_log_group.device_telemetry](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_cloudwatch_log_group.rds](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_cloudwatch_log_group.vpc_flow](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_db_instance.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance) | resource |
| [aws_db_subnet_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_subnet_group) | resource |
| [aws_default_security_group.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/default_security_group) | resource |
| [aws_eip.nat](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eip) | resource |
| [aws_eks_access_entry.admin](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_access_entry) | resource |
| [aws_eks_access_policy_association.admin](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_access_policy_association) | resource |
| [aws_eks_cluster.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_cluster) | resource |
| [aws_eks_pod_identity_association.cp_runtime](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_pod_identity_association) | resource |
| [aws_eks_pod_identity_association.eso](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_pod_identity_association) | resource |
| [aws_eks_pod_identity_association.external_dns](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_pod_identity_association) | resource |
| [aws_eks_pod_identity_association.telemetry_relay](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_pod_identity_association) | resource |
| [aws_flow_log.vpc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/flow_log) | resource |
| [aws_iam_role.auto_node](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.cp_runtime](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.device_telemetry_writer](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.eso](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.external_dns](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role.vpc_flow](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) | resource |
| [aws_iam_role_policy.cp_runtime](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.device_telemetry_writer](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.eso](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.external_dns](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.vpc_flow](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy_attachment.auto_node_ecr_pull](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.auto_node_minimal](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.cluster_block_storage](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.cluster_compute](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.cluster_eks](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.cluster_load_balancing](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.cluster_networking](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role_policy_attachment) | resource |
| [aws_internet_gateway.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/internet_gateway) | resource |
| [aws_nat_gateway.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/nat_gateway) | resource |
| [aws_route53_record.acm_validation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_record) | resource |
| [aws_route53_zone.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_zone) | resource |
| [aws_route_table.private](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table) | resource |
| [aws_route_table.public](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table) | resource |
| [aws_route_table_association.private](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association) | resource |
| [aws_route_table_association.public](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route_table_association) | resource |
| [aws_secretsmanager_secret.db_password](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret) | resource |
| [aws_secretsmanager_secret.device_jwt_signing_key](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret) | resource |
| [aws_secretsmanager_secret.device_secret_pepper](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret) | resource |
| [aws_secretsmanager_secret_version.db_password](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret_version) | resource |
| [aws_secretsmanager_secret_version.device_jwt_signing_key](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret_version) | resource |
| [aws_secretsmanager_secret_version.device_secret_pepper](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/secretsmanager_secret_version) | resource |
| [aws_security_group.db](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/security_group) | resource |
| [aws_subnet.private](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) | resource |
| [aws_subnet.public](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) | resource |
| [aws_vpc.this](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc) | resource |
| [aws_vpc_endpoint.s3](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_endpoint) | resource |
| [aws_availability_zones.available](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/availability_zones) | data source |
| [aws_availability_zones.existing](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/availability_zones) | data source |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.cluster_assume](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.cp_runtime](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.device_telemetry_writer](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.device_telemetry_writer_assume](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.node_assume](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |
| [aws_secretsmanager_secret.device_secret_pepper](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/secretsmanager_secret) | data source |
| [aws_subnet.private](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/subnet) | data source |
| [aws_subnet.public](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/subnet) | data source |
| [aws_vpc.existing](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/vpc) | data source |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| app\_domain\_name | Hostname the control plane is served at, e.g. "pontem.example.com". The ACM certificate covers exactly this name, and it becomes the chart's ingress.domain. Changing it replaces the certificate and nothing else; the old certificate stays attached until the new one is issued. | `string` | n/a | yes |
| cluster\_admin\_principal\_arns | IAM principal ARNs granted cluster-admin on the EKS cluster. This is the ONLY path to the Kubernetes API: a principal absent from this list cannot run kubectl no matter what IAM permissions it holds, including the one that created the cluster. Include the principal that will run the install steps, or the install cannot proceed. | `list(string)` | n/a | yes |
| cluster\_endpoint\_public\_access\_cidrs | CIDRs allowed to reach the public EKS API endpoint. Anything outside them cannot reach the Kubernetes API at all; the endpoint is also IAM-gated independently of this list. ["0.0.0.0/0"] allows every source. Ignored, and may be empty, when cluster\_endpoint\_public\_access is false. | `list(string)` | n/a | yes |
| oidc\_audience | OIDC API audience the control plane validates access tokens against, and that the admin app requests tokens for. These must be the same value or the API rejects every token the UI sends. | `string` | n/a | yes |
| oidc\_client\_id | Client ID of the public single-page-app client the admin UI signs in with. Used only by the browser; the API never sees it. Without it the admin UI renders a blank page while every pod reports healthy. | `string` | n/a | yes |
| oidc\_issuer | OIDC issuer URL, e.g. "https://your-tenant.us.auth0.com/" or "https://your-org.okta.com/oauth2/default". | `string` | n/a | yes |
| alb\_scheme | ALB scheme: internet-facing uses public subnets; internal uses private subnets and requires private client connectivity. | `string` | `"internet-facing"` | no |
| availability\_zone\_count | How many availability zones to spread managed subnets across; ignored when vpc\_id is set. Two is the floor: EKS requires its control-plane subnets in at least two AZs, and so does the RDS subnet group even for a single-AZ instance. Raising it appends a subnet, NAT gateway, and route table per new zone and leaves the existing ones alone; lowering it destroys the highest-numbered zone's subnets and anything running in them. | `number` | `2` | no |
| aws\_organization\_id | Optional AWS Organizations ID (for example, o-abc123def456). When set, Pod Identity roles also require their source to belong to this organization. | `string` | `null` | no |
| cloudwatch\_log\_retention\_days | Retention for the module's device, EKS, RDS, and VPC Flow Log groups. 0 keeps them forever. | `number` | `90` | no |
| cluster\_deletion\_protection | Refuse to delete the EKS cluster. While true, `terraform destroy` fails until it is set false and applied. | `bool` | `true` | no |
| cluster\_endpoint\_public\_access | Turn on the public EKS API endpoint. False leaves only the private endpoint, reachable from inside the VPC alone; this module creates no bastion or VPN, so turn it off only once you have another way in, such as a Tailscale operator proxy or a bastion you run. cluster\_endpoint\_public\_access\_cidrs is ignored while this is false. | `bool` | `true` | no |
| create\_route53\_zone | Create a Route53 hosted zone for app\_domain\_name. Cannot be used with route53\_zone\_id. Delegate the hostname to route53\_name\_servers before the full apply; see the README. | `bool` | `false` | no |
| db\_allocated\_storage | Initial RDS storage in GiB. Storage autoscaling is on (see db\_max\_allocated\_storage), so this is a starting point, not a ceiling. | `number` | `20` | no |
| db\_backup\_retention\_period | Days of automated RDS backups. Also the window for point-in-time recovery, which is the only thing that recovers from a bad migration or a mistaken delete. Zero disables backups entirely. | `number` | `14` | no |
| db\_deletion\_protection | Refuse to delete the database instance. While true, `terraform destroy` fails until it is set false and applied. | `bool` | `true` | no |
| db\_engine\_version | RDS Postgres MAJOR version. Major-only on purpose: RDS then owns the minor and patches it, whereas pinning a minor fights auto\_minor\_version\_upgrade and eventually plans an impossible downgrade. | `string` | `"18"` | no |
| db\_instance\_class | RDS instance class. Changing it is an in-place modification with a short failover, not a replacement. | `string` | `"db.t4g.medium"` | no |
| db\_max\_allocated\_storage | Ceiling for RDS storage autoscaling, in GiB. Must be at least db\_allocated\_storage. | `number` | `200` | no |
| db\_multi\_az | Run the database as a Multi-AZ deployment with a synchronous standby. Roughly doubles the instance cost. False turns an AZ failure into an outage plus a restore from backup; the database is the control plane's only durable store. | `bool` | `true` | no |
| db\_name | Application database name inside the instance. CHANGING THIS REPLACES THE DATABASE INSTANCE and destroys its data. | `string` | `"pontem"` | no |
| db\_password\_version | Version of the generated database password. Raising it changes the secret and RDS password, but running pods keep the old value until restarted. | `number` | `1` | no |
| db\_user | Postgres user the application authenticates as. This is the instance's master user, so it is created with the instance; CHANGING IT REPLACES THE DATABASE. | `string` | `"app"` | no |
| device\_jwt\_signing\_key\_version | Version of the generated device JWT signing key. Raising this value invalidates every enrolled device's JWT. | `number` | `1` | no |
| device\_secret\_pepper\_version | Version of the generated device secret pepper. Increase only for deliberate rotation; running devices re-key their caches after receiving the new pepper. | `number` | `1` | no |
| distribution | Per-tenant distribution sources rendered into the chart values. agent.registryId selects the agent release mirror and allowFallback says whether devices may still use the public source. cli.registryId selects the CLI release mirror, an object-storage registry whose bucket allow-list names exactly the mirror bucket; a configured CLI source never falls back. Registry rows and credentials must already exist in the control plane. | <pre>object({<br/>    tenants = map(object({<br/>      agent = optional(object({<br/>        registryId    = string<br/>        allowFallback = optional(bool)<br/>      }))<br/>      cli = optional(object({<br/>        registryId = string<br/>      }))<br/>    }))<br/>  })</pre> | `null` | no |
| enable\_registry\_proxy | Let devices pull private ECR images through app\_domain\_name. Read the README section "Turn on the registry proxy" before enabling. | `bool` | `false` | no |
| enable\_telemetry\_relay | Let devices send logs to CloudWatch through app\_domain\_name. Needs a pontem-control chart release newer than v0.37.0. | `bool` | `false` | no |
| enable\_vpc\_flow\_logs | Capture managed-VPC traffic metadata in CloudWatch. Ignored when vpc\_id is set; existing VPC logging stays customer-managed. This adds CloudWatch ingestion and storage costs. | `bool` | `true` | no |
| existing\_device\_secret\_pepper\_secret\_arn | Full ARN of an existing device pepper secret in the provider's account and region. Null generates a pepper. The caller owns its value (standard base64 of 32 bytes), rotation, and any customer-managed KMS decryption grant for the ESO role. See the README before switching a generated pepper to existing mode. | `string` | `null` | no |
| kubernetes\_version | EKS Kubernetes version. Must be >= 1.30: the pontem-control chart uses the native preStop sleep action, which does not exist before 1.30. The cluster's upgrade policy is STANDARD, so AWS auto-upgrades a version once it leaves standard support — after that happens, this must be raised to the version the cluster is actually on or every apply fails proposing a downgrade. | `string` | `"1.36"` | no |
| name\_prefix | Prefix for every resource name this module creates. CHANGING THIS REPLACES THE CLUSTER AND THE DATABASE, destroying the data in them. Two stacks in one account need different prefixes. | `string` | `"pontem-control"` | no |
| namespace | Kubernetes namespace the chart is installed into. The Pod Identity associations bind service accounts in this namespace, so it must match the namespace you pass to `helm install`; if they drift, the pods start but get no AWS credentials. | `string` | `"pontem-control"` | no |
| oidc\_cli\_client\_id | Client ID of the native-app client the CLI signs in with (`pontem login --device`). It must allow the device authorization grant and refresh tokens. Used only by the CLI; the admin UI never sees it. Without it the CLI can sign in only with an API key. | `string` | `null` | no |
| pod\_identity\_service\_accounts | Service accounts in `namespace` bound to the control-plane runtime role. The chart's api and worker pods both need AWS credentials for tenant-secret storage. Add "mcp" only if you enable the mcp deployment (it is off unless you set mcp.host in the chart). | `list(string)` | <pre>[<br/>  "api",<br/>  "worker"<br/>]</pre> | no |
| private\_subnet\_ids | Existing private subnets for EKS and RDS, spanning at least two standard AZs in vpc\_id. Internal ALBs also use this list, requiring one subnet per AZ. Empty when creating a VPC. | `list(string)` | `[]` | no |
| public\_subnet\_ids | Existing ALB public subnets: one per AZ, in at least two standard AZs in vpc\_id. Required for an internet-facing ALB with vpc\_id; otherwise must be empty. | `list(string)` | `[]` | no |
| route53\_zone\_id | ID of an existing Route53 hosted zone for app\_domain\_name. Set this or create\_route53\_zone to automate ACM validation and application DNS. Leave both unset to create the returned acm\_validation\_records yourself. | `string` | `null` | no |
| secret\_recovery\_window\_days | Days a deleted secret stays recoverable. AWS keeps the deleted secret's NAME reserved for this long and rejects re-creating it, so `terraform destroy` followed by a fresh apply fails with "already scheduled for deletion" until the window expires. 0 deletes immediately, which makes repeated build-and-tear-down cycles work. | `number` | `30` | no |
| single\_nat\_gateway | Managed-VPC setting, ignored when vpc\_id is set. Route private-subnet NAT egress through one gateway instead of one per AZ; same-region S3 traffic uses the gateway endpoint. True saves roughly $33/month per AZ dropped, and makes NAT egress from every AZ depend on the one NAT gateway's AZ staying up. | `bool` | `false` | no |
| tags | Extra tags merged onto every resource this module creates, on top of its own Project/ManagedBy tags. | `map(string)` | `{}` | no |
| vpc\_cidr | CIDR block for the dedicated VPC; ignored when vpc\_id is set. It is carved into one public and one private subnet per availability zone, each four bits narrower than this block — /20 subnets out of the default /16. CHANGING THIS REPLACES THE VPC and everything inside it, including the cluster and the database. | `string` | `"10.0.0.0/16"` | no |
| vpc\_id | Existing VPC to use without managing its networking. Null creates a dedicated VPC. Changing an existing deployment's VPC is not an in-place migration. | `string` | `null` | no |
| wif\_audience | GCP Workload Identity Federation audience for GCP-backed features. Pontem issues it after receiving this module's aws\_account\_id and cp\_runtime\_assumed\_role\_arn outputs. Leave empty when no GCP-backed features are enabled. | `string` | `""` | no |

## Outputs

| Name | Description |
| ---- | ----------- |
| acm\_certificate\_arn | ACM certificate ARN for app\_domain\_name. When route53\_zone\_id is set or create\_route53\_zone is true, reading this output implies the certificate is ISSUED. |
| acm\_validation\_records | DNS validation records to create when neither route53\_zone\_id nor create\_route53\_zone is set, keyed by domain name. The certificate stays PENDING\_VALIDATION — and the ALB will never finish attaching it — until these resolve. Empty when the module created them itself. |
| app\_url | Where the control plane will answer once the chart is installed and DNS points app\_domain\_name at the ALB. |
| aws\_account\_id | Account these resources were created in. Pontem pins the federation to this account as well as to the role below, so send both. |
| aws\_region | Region these resources were created in, read from the provider. Needed by the External Secrets Operator store, which names its region explicitly. |
| cluster\_name | EKS cluster name, which aws eks commands take and which equals name\_prefix. |
| cp\_runtime\_assumed\_role\_arn | When enabling a GCP-backed feature, send this to Pontem with aws\_account\_id to get your wif\_audience. It is the session-stripped assumed-role form (arn:aws:sts::<account>:assumed-role/<role>), which is what GCP Workload Identity Federation exposes as the role attribute and what its trust condition matches; the arn:aws:iam::...:role/... form of the same role does not match, and the federation denies without saying why. |
| db\_endpoint | RDS endpoint hostname, without the port. |
| db\_password\_secret\_name | Secrets Manager name of the database password rendered into helm\_values. |
| device\_jwt\_signing\_key\_secret\_name | Secrets Manager name of the device-JWT signing key rendered into helm\_values. |
| device\_secret\_pepper\_secret\_name | Secrets Manager name of the device secret pepper rendered into helm\_values. |
| helm\_values | Rendered pontem-control chart values for this deployment. Write it to a file with `terraform output -raw helm_values > values.yaml` and pass it to helm. |
| namespace | Namespace to install the chart into. The Pod Identity associations bind service accounts in this namespace, so `helm install -n` must match it. |
| private\_subnet\_ids | Private subnet IDs. Nodes run here and the RDS subnet group spans them. |
| route53\_name\_servers | Name servers for the hosted zone created when create\_route53\_zone is true. Delegate app\_domain\_name to these servers before the full apply; see the README. |
| update\_kubeconfig\_command | Command that points kubectl at this cluster. Only principals listed in cluster\_admin\_principal\_arns can use the resulting context. |
| vpc\_id | ID of the managed or supplied VPC. The join point for anything else you run in the same network. |
<!-- END_TF_DOCS -->
