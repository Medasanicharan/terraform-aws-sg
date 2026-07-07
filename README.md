# terraform-aws-sg-module

Creates a single, bare security group (no ingress rules) with an
allow-all egress rule. Meant to be instantiated once per tier
(`alb`, `ecs`, `rds`, ...) with `count`/`for_each` from the calling root
module, which then attaches its own `aws_security_group_rule` resources
on top — keeping the module itself rule-agnostic and the ingress chain
(ALB → ECS → RDS) explicit and readable at the root.

## Usage

```hcl
module "sg" {
  count  = length(var.sg_names)
  source = "git::https://github.com/<YOUR_GITHUB_ORG>/terraform-aws-sg-module.git?ref=main"

  project        = var.project_name
  environment    = var.environment
  sg_name        = var.sg_names[count.index]        # e.g. "alb", "ecs", "rds"
  sg_description = var.sg_descriptions[count.index]
  vpc_id         = module.vpc.vpc_id
}
```

## Inputs

| Name             | Type       | Default | Description                                   |
|-------------------|------------|---------|-------------------------------------------------|
| `project`           | string      | –       | Used to build the SG name and default tags.       |
| `environment`         | string      | –       | e.g. `dev`, `prod`.                                  |
| `sg_name`               | string      | –       | Tier identifier, e.g. `alb`, `ecs`, `rds`.              |
| `sg_description`          | string      | –       | Human-readable SG description.                            |
| `vpc_id`                    | string      | –       | VPC the SG is created in.                                    |
| `sg_tags`                     | map(any)     | `{}`    | Extra tags merged in on top of the module's own tags.           |

## Outputs

| Name     | Description             |
|-----------|---------------------------|
| `sg_id`     | ID of the created security group. |

## Notes

- No ingress rules are defined in this module by design — attach them at
  the root using `aws_security_group_rule` resources that reference other
  security groups (`source_security_group_id`), never bare CIDRs, for
  anything past the internet-facing tier.
