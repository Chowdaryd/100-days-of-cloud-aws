![Creating an AWS Key Pair](banner.png)

# Creating an AWS Key Pair

> **A Guide for Phased Infrastructure Migration to AWS**
> Scope: EC2 RSA key pair provisioning via Console and AWS CLI &nbsp;·&nbsp; Region: `us-east-1` (N. Virginia)

---

## Contents

1. [Overview](#1-overview)
2. [Task Requirements](#2-task-requirements)
3. [Prerequisites](#3-prerequisites)
4. [Method A — AWS Management Console](#4-method-a--aws-management-console)
5. [Method B — AWS CLI](#5-method-b--aws-cli)
6. [CLI Command Reference](#6-cli-command-reference)
7. [Best Practices & Troubleshooting](#7-best-practices--troubleshooting)

---

## 1. Overview

For practice purposes, this guide follows a **phased migration approach** to AWS, where infrastructure is provisioned in small, controlled units rather than as a single large transition. A key pair is one of the first building blocks: it provides the cryptographic credentials used to securely authenticate to EC2 instances over SSH (Linux) or to retrieve the administrator password (Windows).

This guide explains what a key pair is, then walks through creating one named **`devops-kp`** of type **RSA** in the **`us-east-1`** region using two methods: the AWS Management Console and the AWS CLI.

### What is a key pair?

![How an AWS Key Pair Works](key-pair-diagram.png)

A key pair consists of a **public key** that AWS stores and a **private key** that you keep. AWS retains the public key and places it on instances you launch; you hold the matching private key. When you connect, the two are checked against each other to prove your identity — **the private key is never transmitted**.

| Component | Who holds it | Notes |
|-----------|-------------|-------|
| **Public key** | AWS | Injected into instances at launch. |
| **Private key** | You | Downloaded once at creation; AWS does **not** store it. If lost, it cannot be recovered. |
| **Key type** | — | AWS supports RSA and ED25519. This task requires **RSA**. |

---

## 2. Task Requirements

The key pair must meet the following specifications:

| Specification | Value |
|---------------|-------|
| Name | `devops-kp` |
| Key type | RSA |
| Region | `us-east-1` (N. Virginia) |
| Private key format | `.pem` (OpenSSH/Linux) or `.ppk` (PuTTY) |

---

## 3. Prerequisites

- Access to the AWS account, retrievable on the `aws-client` host with the `showcreds` command.
- The region set to **`us-east-1`** for every action.
- **For the CLI method:** the AWS CLI installed, plus programmatic access keys (Access Key ID and Secret Access Key). The `showcreds` output provides console sign-in details; programmatic keys may need to be created separately under IAM.

> **Note:** The console username and password from `showcreds` are for **web sign-in only**. The AWS CLI authenticates with **access keys**, not the console password.

---

## 4. Method A — AWS Management Console

**Step 1 — Sign in**
Open the console sign-in URL from `showcreds` in your browser. Sign in with the IAM username and password (for example, user `kk_labs_user_296590`).

**Step 2 — Set the region**
In the top-right region selector, choose **US East (N. Virginia) `us-east-1`**. This must be set before creating the key pair.

**Step 3 — Open the Key Pairs page**
In the top search bar, type **EC2** and open the EC2 service. In the left navigation, under **Network & Security**, click **Key Pairs**.

**Step 4 — Create the key pair**
1. Click **Create key pair** (top-right).
2. Set **Name** to `devops-kp`.
3. Set **Key pair type** to **RSA**.
4. Choose the private key format: `.pem` for OpenSSH/Linux, or `.ppk` for PuTTY.
5. Click **Create key pair**. The private key downloads automatically and is shown **only once**.

**Step 5 — Verify**
On the Key Pairs list, confirm `devops-kp` appears with type `rsa`.

---

## 5. Method B — AWS CLI

![Creating a key pair from the AWS CLI](cli-banner.png)

**Step 1 — Confirm or configure credentials**

Lab hosts often pre-configure the CLI. First check whether it is already authenticated:

```bash
aws sts get-caller-identity
```

If this returns an account and user identity, skip to Step 2. If it returns a credentials error, configure the CLI with your access keys:

```bash
aws configure
# AWS Access Key ID     : <your access key id>
# AWS Secret Access Key : <your secret access key>
# Default region name   : us-east-1
# Default output format : json
```

**Step 2 — Create the key pair**

Create the RSA key pair and save the private key material to a `.pem` file:

```bash
aws ec2 create-key-pair \
  --key-name devops-kp \
  --key-type rsa \
  --region us-east-1 \
  --query 'KeyMaterial' \
  --output text > devops-kp.pem
```

What each option does:

| Option | Purpose |
|--------|---------|
| `--key-name devops-kp` | Sets the key pair name. |
| `--key-type rsa` | Sets the type to RSA (the alternative is `ed25519`). |
| `--region us-east-1` | Creates it in the required region. |
| `--query 'KeyMaterial' --output text` | Extracts only the private key body, redirected into the `.pem` file. |

**Step 3 — Secure the private key**

Restrict the file permissions so only your user can read it (required by SSH):

```bash
chmod 400 devops-kp.pem
```

**Step 4 — Verify**

Confirm the key pair exists and is of type `rsa`:

```bash
aws ec2 describe-key-pairs \
  --key-name devops-kp \
  --region us-east-1
```

A successful response lists the key pair with `"KeyType": "rsa"`.

---

## 6. CLI Command Reference

```bash
# Check current identity / credentials
aws sts get-caller-identity

# Configure credentials (if needed)
aws configure

# Create an RSA key pair and save the private key
aws ec2 create-key-pair \
  --key-name devops-kp \
  --key-type rsa \
  --region us-east-1 \
  --query 'KeyMaterial' \
  --output text > devops-kp.pem

# Lock down the private key file
chmod 400 devops-kp.pem

# Verify the key pair
aws ec2 describe-key-pairs --key-name devops-kp --region us-east-1

# Connect to an instance using the key
ssh -i devops-kp.pem ec2-user@<instance-public-ip>
```

---

## 7. Best Practices & Troubleshooting

- **Back up the private key.** AWS does not store it; if lost, you must create a new key pair.
- **Never commit private keys to Git.** Keep `*.pem` and `*.ppk` files out of version control (see [`.gitignore`](.gitignore)).
- **Set correct permissions.** SSH refuses keys that are too permissive — use `chmod 400 devops-kp.pem`.
- **Match region and key pair.** A key pair exists only in the region where it was created; launching an instance in another region won't see it.
- **`.pem` vs `.ppk`.** Use `.pem` for OpenSSH/Linux/macOS and `.ppk` for PuTTY on Windows (convert with PuTTYgen if needed).

---

<sub>Part of the <b>100 Days of Cloud (AWS)</b> series · Region <code>us-east-1</code> · For practice purposes.</sub>
