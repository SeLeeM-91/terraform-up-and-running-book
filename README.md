# Terraform: Up & Running, 3rd edition - my worked examples

I worked through the examples in *Terraform: Up & Running* (3rd edition) and built each one myself in AWS, folder by folder. Every example was applied in my own AWS account (us-east-1, free tier) and destroyed again afterwards. Each folder has its own README with what it does and the commands to run it.

| Folder | What it covers |
| --- | --- |
| `00.hello-terraform` | First example: one EC2 instance from a single `main.tf`. |
| `01.deploying.one.server` | Deploying one server, with the AWS credentials coming from a CLI profile instead of the code. |
| `02.operational.web.server` | A web server that starts an HTTP service through `user_data` and answers on port 8080, plus the security group rule that opens the port. |
| `03.operational.web.server.with.vars` | The same server with input variables for the port and an output for the public IP. |
| `04.webserver.cluster.with.loadbalancer` | A cluster behind an Application Load Balancer: launch template, Auto Scaling Group (2 to 10 instances), target group, listener and health checks. |
| `05.dealing.with.workspaces` | Placeholder only: the files in this folder are still empty. |

What I took from it: how state works and why it can't stay on one laptop, the difference between resources and data sources, using variables and outputs to keep a config readable, and how an ALB with a target group and an Auto Scaling Group removes the single point of failure. The subnet, security group and health check parts were the closest to what I already know from networking.

`*.tfstate`, `*.tfstate.backup` and `.terraform` are ignored, so no state or provider files are committed.
