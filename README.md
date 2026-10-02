# Vault CA Setup Automation

PowerShell automation for setting up and managing a local Certificate Authority (CA) using **HashiCorp Vault, Docker, and OpenSSL**.

The script automates Vault startup, PKI configuration, Root CA creation, certificate issuance, revocation, and CRL management through an interactive CLI.

## Architecture

```text
                    Developer
                        |
                        v
       +---------------------------------+
       | Vault-PKI-Interface-Manager.ps1 |
       +----------------+----------------+
                        |
              +---------+---------+
              |                   |
              v                   v
         +---------+        +------------+
         | OpenSSL |        |   Docker   |
         +----+----+        +-----+------+
              |                    |
              |                    v
              |              +-----------+
              +------------->|   Vault   |
                             |    PKI    |
                             +-----+-----+
                                   |
                         +---------+---------+
                         |                   |
                         v                   v
                     Root CA          Certificates / CRL
```

## PKI and CA

**Public Key Infrastructure (PKI)** provides the framework for creating, issuing, validating, and revoking digital certificates.

A **Certificate Authority (CA)** is the trusted entity that signs and issues certificates. In this project, HashiCorp Vault acts as the local CA through its PKI secrets engine.

```text
Root CA
   |
   | signs
   v
Certificate
   |
   v
Application / API
```

The developer generates a private key and CSR locally using OpenSSL. The CSR is sent to Vault, which signs it and returns the certificate. The private key remains with the developer.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/jkapsalis/Vault_setup_automation.git
cd Vault_setup_automation
```

### 2. Verify requirements

```powershell
docker --version
openssl version
```

Required:

* Windows 10/11
* PowerShell 5.1+
* Docker Desktop
* OpenSSL
* Git

### 3. Run the automation

```powershell
.\Vault-PKI-Interface-Manager.ps1
```

The script automatically starts Vault, retrieves the development token, configures the PKI engine, creates the Root CA and signing role, and opens the management menu.

## Workflow

```text
Start Vault-PKI-Interface-Manager.ps1
        |
        v
Check Docker / OpenSSL
        |
        v
Start or detect Vault
        |
        v
Set VAULT_ADDR / VAULT_TOKEN
        |
        v
Configure PKI
        |
        v
Create Root CA
        |
        v
Create Certificate Role
        |
        v
Generate Key + CSR
        |
        v
Sign CSR with Vault
        |
        v
Certificate Issued
        |
        +------> Use Certificate
        |
        v
       Revoke
        |
        v
       CRL
```

## Certificate Lifecycle

```text
Private Key
     |
     v
    CSR
     |
     v
   Vault PKI
     |
     v
Certificate
     |
     v
Application / API
     |
     v
Revocation
     |
     v
    CRL
```

## Features

* Automated Vault startup and configuration
* Automatic Vault token retrieval for local development
* PKI engine and Root CA initialization
* Private key and CSR generation
* Certificate signing and revocation
* CRL management
* Vault status and logs
* Interactive PowerShell menu

## Security Notice

This project is intended for **local development, testing, and proof-of-concept environments**.

It uses Vault's development server mode and should **not be used as a production CA**. Production environments require proper authentication, policies, secure storage, TLS, key protection, auditing, and an appropriate Root/Intermediate CA hierarchy.
