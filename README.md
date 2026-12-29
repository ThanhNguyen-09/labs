# Labs: cloud security and intrusion detection

Step-by-step write-ups of my hands-on projects, published as a Hugo site.

**Read online:** https://thanhnguyen-09.github.io/labs/

## Contents

| Lab | What you will find | Source code |
|---|---|---|
| [ECS Fargate Microservices](https://thanhnguyen-09.github.io/labs/1-ecs-fargate-microservices/) | Terraform deployment on AWS with private subnets and no NAT Gateway, WAF, GuardDuty, auto scaling and a CI/CD pipeline. English and Vietnamese. | [ecs-fargate-microserviecs](https://github.com/ThanhNguyen-09/ecs-fargate-microserviecs) |
| [Agent-IDS](https://thanhnguyen-09.github.io/labs/2-agent-ids/) | Suricata plus an LLM agent: how it works, deployment, benchmark results, errors and fixes. English. | [agent-ids](https://github.com/ThanhNguyen-09/agent-ids) |

## Run locally

Requires [Hugo](https://gohugo.io/) extended (the deploy workflow uses 0.134.3).

```bash
git clone https://github.com/ThanhNguyen-09/labs.git
cd labs
hugo server
```

## Deployment

Every push to `main` builds the site with GitHub Actions and publishes it to the `gh-pages` branch.

## Credits

Theme: [hugo-theme-learn](https://github.com/matcornic/hugo-theme-learn).
