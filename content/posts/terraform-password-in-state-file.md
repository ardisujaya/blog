---
title: "Terraform hides your password, then saves it in plain text"
date: 2027-01-01T08:45:00+08:00
draft: false
tags: ["terraform", "security"]
summary: "sensitive = true hides a password on screen, but the state file still has it. Here is how to keep it out, and what the fix leaves behind."
---

## The issue

You mark a password as sensitive and pass it to a resource:

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}

resource "kubernetes_secret_v1" "db" {
  metadata { name = "db" }
  data = { password = var.db_password }
}
```

The plan looks safe: `data = (sensitive value)`. Now look in the state:

```bash
terraform state pull | grep password
```

Example output:

```text
"password": "S3cret-demo"
```

Anyone who can read the state can read the password. A saved plan file has it too.

## Why it happens

`sensitive` only hides the value in Terraform's output. Terraform still stores it in the state, so it can compare it on the next run.

## The solution

Make the variable `ephemeral` (Terraform 1.10+), and pass it to a write-only argument (1.11+). Terraform sends the value but doesn't store it:

```hcl
variable "db_password" {
  type      = string
  sensitive = true
  ephemeral = true
}

resource "kubernetes_secret_v1" "db" {
  metadata { name = "db" }
  data_wo          = { password = var.db_password }
  data_wo_revision = 1
}
```

Write-only arguments usually end in `_wo`. Your provider must support them for that resource.

## Two traps

**The old password stays behind.** In a test on an existing secret (Terraform 1.17.3, Kubernetes provider 3.6.0), the old password was still in the state after the apply. Old state versions and backups have it too. So change the password itself: what is left in the state is then useless.

**A new password does nothing by itself.** Terraform can't see that a write-only value changed, so the plan says `No changes`. Raise the revision in the same change:

```hcl
data_wo_revision = 2
```

## Next time

- Keep state in a remote backend with encryption and limited access. It can hold other secrets.
- Never commit state or plan files to Git.
- After an apply, search the state for the secret. Don't trust the plan output.

Source: [Terraform docs, Manage sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)
