# CloudFormation Nested Stack Template : Simple EMail Service Identity

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-Python%20%7C%20YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-ses-email-identity/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/a6b789898e071aaaf209977d77b91032/raw/cfn-nested-aws-ses-email-identity.json)](https://gist.github.com/subhamay-bhattacharyya/a6b789898e071aaaf209977d77b91032)

---

## Overview

`cloudformation/template.yaml` is a root CloudFormation stack that optionally registers an [Amazon SES](https://aws.amazon.com/ses/) email identity. The identity is either an email address or a domain, and the AWS account can send email from it once it is verified.

The identity is created only when `SesEmailIdentity` is set. Leave it empty and the stack creates no resources.

## Resources

| Logical ID | Type | Created when | Description |
| --- | --- | --- | --- |
| `SesEmailIdentityResource` | `AWS::SES::EmailIdentity` | `SesEmailIdentity` is non-empty | Registers the email address or domain as an SES identity, tagged with `Project`, `Environment` and `CiSuffix` |

## Parameters

| Parameter | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `ProjectName` | String | Yes | — | 1–64 characters; lowercase letters, numbers and hyphens; must start and end with a letter or number |
| `Environment` | String | Yes | — | 1–16 characters; lowercase letters and numbers only (for example `devl`, `stag`, `prod`) |
| `CiSuffix` | String | No | `""` | Up to 16 characters; lowercase letters, numbers and hyphens. Use it in CI so test stacks do not collide. |
| `SesEmailIdentity` | String | No | `""` | An email address (`alerts@example.com`) or a domain (`example.com`). Empty skips creation. |

## Outputs

| Output | Description |
| --- | --- |
| `SesEmailIdentityName` | The SES identity created by the stack. Present only when `SesEmailIdentity` is set. |

## Deploy

`cloudformation/parameters.json` and `cloudformation/stack-config.json` hold the default values and stack name used by this repository.

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-nested-aws-ses-email-identity-stack \
  --parameter-overrides \
    ProjectName=cfn-nested \
    Environment=devl \
    SesEmailIdentity=alerts@example.com \
  --region us-east-1
```

To deploy without an SES identity, omit `SesEmailIdentity` (or pass an empty value).

## Verify the Identity

- **Email address:** SES sends a verification email. The identity stays `PENDING` until the link in that email is clicked.
- **Domain:** SES requires DNS records (DKIM CNAMEs, and optionally a verification TXT record). Add them to the domain's DNS. The identity stays `PENDING` until they resolve. Get the records from the SES console or with `aws sesv2 get-email-identity --email-identity example.com`.

> **Note:** New SES accounts start in the sandbox, which limits sending to verified identities. Request production access in SES before sending to unverified recipients.

## Validate

```bash
cfn-lint cloudformation/template.yaml
aws cloudformation validate-template --template-body file://cloudformation/template.yaml --region us-east-1
```

## License

MIT
