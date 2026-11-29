# CLAUDE.md — portfolio-infrastructure

Terraform for the backend's AWS footprint: VPC, security group, EC2, ECR, IAM. Region `us-east-2`, AWS CLI profile `portfolio`. Default branch `master`.

## Commands (run in `environments/dev/`)

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan  -var-file=secrets.tfvars
terraform apply -var-file=secrets.tfvars   # ask first, every time
```

- **Never run `apply` or `destroy` without asking.** Show the `plan` output first.
- State is remote: S3 bucket `portfolio-infrastructure-dev-terraform-state-bucket` (see `versions.tf`). `environments/dev/backend/` is the one-time bootstrap that creates that bucket; it keeps a local state file. Leave it alone.
- Modules live in `modules/providers/aws/{network,security-group,backend,ecr,iam}`.

## Secrets (gitignored, never read or print)

`secrets.tfvars`, the generated `*.pem` key pair, `*.tfstate*`, and `environments/dev/portfolio-backend/.env` (the production compose env).

## Gotchas

- EC2 bootstrap is `environments/dev/user-data.sh` (creates `/opt/portfolio-backend`). The README is stale here: it says `ec2-setup.sh` and `/home/ec2-user/portfolio-backend`. Trust the code.
- `environments/dev/portfolio-backend/docker-compose.yml` is the compose file deployed to EC2 (`network_mode: host` for WebRTC UDP).
- Not in Terraform: the Cloudflare tunnel and TURN app, and Vercel (frontend).

## Tools

- **AWS MCP (`aws-mcp`)**: managed AWS MCP server, `--read-only`, profile `portfolio`; also searches current AWS docs. Use it to inspect live resources and check for drift. Make changes through Terraform, not through the MCP.
- **Cloudflare MCP + skills** (`cloudflare` plugin): inspect the tunnel, DNS and TURN keys. Ask before changing anything in the Cloudflare account.
