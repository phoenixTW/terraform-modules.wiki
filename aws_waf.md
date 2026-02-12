# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "aws_waf" {
  source = "git::https://github.com/phoenixTW/terraform-modules.git?ref=aws_waf/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.1.0, < 2.0.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >= 5.0.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | >= 5.0.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_cloudwatch_log_group.waf_acl_cloudwatch_log_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_log_group) | resource |
| [aws_kms_key.kms_key_waf_cloudwatch_log_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kms_key) | resource |
| [aws_wafv2_web_acl.waf_acl](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/wafv2_web_acl) | resource |
| [aws_wafv2_web_acl_association.waf_acl_association](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/wafv2_web_acl_association) | resource |
| [aws_wafv2_web_acl_logging_configuration.waf_acl_logging_configuration](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/wafv2_web_acl_logging_configuration) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.waf_cloudwatch_log_group_kms_key_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_region.current_region](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_acl_description"></a> [acl\_description](#input\_acl\_description) | ACL description for WAF | `string` | n/a | yes |
| <a name="input_acl_name"></a> [acl\_name](#input\_acl\_name) | ACL name for WAF | `string` | n/a | yes |
| <a name="input_acl_scope"></a> [acl\_scope](#input\_acl\_scope) | acl scope REGIONAL or CLOUDFRONT | `string` | `"CLOUDFRONT"` | no |
| <a name="input_rate_limit"></a> [rate\_limit](#input\_rate\_limit) | Rate limit for WAF | `number` | `2000` | no |
| <a name="input_rate_limit_evaluation_window"></a> [rate\_limit\_evaluation\_window](#input\_rate\_limit\_evaluation\_window) | Rate limit evaluation window for WAF | `number` | `120` | no |
| <a name="input_resource_arns"></a> [resource\_arns](#input\_resource\_arns) | ELB id for association to waf | `list(string)` | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_waf_cloudwatch_log_group_name"></a> [waf\_cloudwatch\_log\_group\_name](#output\_waf\_cloudwatch\_log\_group\_name) | WAF cloudwatch log group name |
| <a name="output_waf_web_acl_arn"></a> [waf\_web\_acl\_arn](#output\_waf\_web\_acl\_arn) | WAF wen ACL arn |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-02-12)

- :twisted_rightwards_arrows:**[PR #2](https://github.com/phoenixTW/terraform-modules/pull/2)** - feat(aws_waf): added new module aws_waf.
- feat(aws_waf): added new module for aws_waf.