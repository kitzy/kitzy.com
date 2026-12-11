---
layout: post
title: "HashiCorp went quiet, so I moved my homelab to OpenTofu"
description: "HCP Terraform went dark after a breach, and a day later there was still no word on when it would be back. I had a change to make, so I moved all four of my Terraform roots to OpenTofu with encrypted state in R2."
date: 2026-12-10
tags: [projects, open source]
---

On Wednesday morning, HashiCorp suspended HCP Terraform.

The [security bulletin](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844) said HashiCorp had found unauthorized access inside the service most of us still call Terraform Cloud. It came after several days of updates about suspicious activity in HashiCorp's CI systems. The [status page](https://status.hashicorp.com) promised regular updates on when service would come back.

Then nothing. More than a day later, the newest update was still the one from 11:13 Eastern on Wednesday.

When a whole service is down, I expect updates every hour. A few hours between them, at most. A rough timeline to resolution would help even more. Instead, I have no idea if HCP Terraform is coming back in five minutes or never.

## Why I was stuck

My homelab lives in [a public Git repo](https://github.com/kitzy/homelab-gitops). It has four Terraform roots: Tailscale, Google Workspace, DigitalOcean, and DNS. Every change goes through a pull request. GitHub Actions runs the plan, posts it as a comment, and applies it when I merge.

All four roots kept their state in HCP Terraform. State is Terraform's record of what exists. Without it, Terraform can't plan, because it has nothing to compare the code to. With HCP suspended, I could read my code, but I couldn't change anything it managed.

I needed to make a change, and I was stuck. So I pivoted.

I did the migration with Claude Code.

I made the architecture decisions, and Claude did the heavy lifting. Along the way, it proposed changes and improvements to the plan. I made the final call every time.

## Where the state lives now

I moved all four roots to [OpenTofu](https://opentofu.org), the open source fork of Terraform.

The way HashiCorp has handled this weakened my confidence in them as a company. An open source tool gives me more options if I ever need to pivot again. I also work for an open source company, and I like using and supporting other open source projects.

Each root now keeps its state in a Cloudflare R2 bucket, one file per root, through OpenTofu's S3-compatible backend. Locking uses a lock file in the same bucket. The token for that bucket can't touch anything else.

The state is also encrypted. OpenTofu added [client-side state encryption](https://opentofu.org/docs/language/state/encryption/) in version 1.7. People had been [asking Terraform for it since 2016](https://terrateam.io/blog/opentofu-feature-preview-state-encryption). My state gets encrypted with AES-GCM before it leaves the CI runner. Encryption is enforced, so OpenTofu refuses to write plain text state at all. Anyone who gets into the bucket gets ciphertext. The R2 keys and the passphrase live in 1Password.

The code changes were small. In each root, the `cloud {}` block became an `s3` backend plus an `encryption` block, with a new variable for the passphrase. The workflows switched from `terraform` to `tofu`, pinned to OpenTofu 1.13.11, and pass the R2 settings at init.

## Rebuilt, not copied

A backend migration usually means pulling state from the old place and pushing it to the new one. I couldn't do that, because HCP was down. I also didn't want to. That state had been sitting inside a breached service, and I had no way to know who had read it or changed it.

So I rebuilt it. Each root got a generated `imports.tf` with an import block for every live resource. OpenTofu then asked the providers what exists, instead of trusting a file. Nothing came over from HCP.

That meant importing 125 resources. Tailscale had 4. Google Workspace had 16, plus a new Fleet directory-sync key. DigitalOcean had 10. DNS had 95: seven Cloudflare zones, 83 records, and five domain registrations. The DNS apply changed nothing, which is what I wanted from it.

## The DNS root fought back

The S3 backend reads credentials from the standard `AWS_*` environment variables. In my DNS root, those variables already hold the Route 53 keys. So the R2 keys go in only through `-backend-config`, where they can't collide.

The DNS plan was also too big to pass to the PR comment through an environment variable. It goes through a file now. And both DNS workflows share one concurrency group, so they can't run at the same time.

## A problem I didn't know I had

Applying the DigitalOcean root redeploys Fleet. The redeploy failed.

Fleet's vulnerability worker had been running at about 100% of its 1 GB of memory for days. The old instance kept limping along. A fresh one got killed on startup. Fleet itself never went down, because it stayed on the previous day's deployment.

I moved that worker to a 2 GB instance. It costs $25 a month instead of $10, and the redeploy went live.

## Plain text state turned a breach into a rotation project

Rebuilding state kept the old state out of my new setup. It didn't make the old state go away.

Terraform state records every resource it manages and every attribute of those resources, secrets included. HashiCorp's own docs say state [can hold initial database passwords and API tokens](https://developer.hashicorp.com/terraform/language/state/sensitive-data). Marking a value `sensitive` hides it in the CLI and the HCP Terraform UI. Terraform still writes it to state, and anyone who can read the state can read the secret.

HCP Terraform does encrypt state at rest, with [envelope encryption through Vault's Transit engine](https://developer.hashicorp.com/terraform/cloud-docs/architectural-details/data-security). HashiCorp runs that encryption, so HashiCorp's systems can decrypt your state to serve it back to you. That protects against a stolen disk. It does a lot less when someone gets inside the environment that does the decrypting, which is what HashiCorp says happened.

So every password and key my Terraform managed was sitting inside an environment where HashiCorp found an attacker. I don't know if anyone read it. HashiCorp says it will tell customers if it finds an impact to their data. I'm not waiting for that email.

I'm rotating all of it. The Fleet directory-sync key is done: the new key is live, an identity provider sync worked, and the old key is deleted. The Fleet database password and the DigitalOcean database admin password are reset. The backup storage keys and the restic password are rotated, and the old ones get removed once tonight's backup proves the new ones work.

Fleet's R2 keys, its license key, and my Healthchecks URLs are still on the list. So is the HCP token and the HCP org itself. Once those are gone, the import files go too.

Each of those is its own small project. I make a new secret, store it in 1Password, push it to the app, redeploy, confirm the app still works, and only then revoke the old one. The backup keys need a full nightly backup to pass before I trust them. That's an evening of work for a homelab with four Terraform roots.

Now picture a company with hundreds of workspaces in HCP Terraform. Every one of them is asking the same question I did: what was in our state, and do we have to assume someone has it? I'd bet most of them are rotating too, with lists a lot longer than mine.

Terraform has started on this problem from another direction. Terraform 1.10 and 1.11 added [ephemeral values and write-only arguments](https://www.hashicorp.com/blog/ephemeral-values-in-terraform), which keep some secrets out of state entirely. That helps with secrets you pass in. It doesn't help when the provider creates the secret and hands it back. DigitalOcean generates my database passwords, and Terraform writes them straight into state. It also only works where each provider has added support, resource by resource.

Encryption covers the whole file, including the secrets I forgot were in there. My state is now encrypted on the CI runner before it goes anywhere. If my storage provider gets breached, the attacker gets a file they can't read. The key lives in 1Password and my CI secrets, not with the company holding the file.

My provider credentials for Cloudflare, DigitalOcean, Route 53, and Tailscale didn't need rotating. They only ever existed as environment variables in GitHub Actions. They never went into state.

## I'm not going back

I won't return to HCP Terraform, even if it comes back tomorrow. More than 24 hours without so much as an update is unacceptable when an entire service is down.

Having everything in a Git repo is what made this possible. It took one evening with Claude instead of a manual scramble.

This is also making me rethink how much I depend on third parties. Then again, I just moved my state from one company's servers to another's. I don't know how much water that argument holds.

What has changed is what that company can see. Cloudflare holds a file it can't read. If R2 gets breached, I won't be working through another rotation list. If R2 goes down, though, I'm stuck again, the same way I was on Wednesday. Encryption fixes the secrets problem. It doesn't fix the dependency.

As I write this, HashiCorp's bulletin still hasn't changed since Wednesday morning.
