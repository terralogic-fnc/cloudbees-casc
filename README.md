CloudBees CI – Configuration as Code (CasC)

This repository contains Configuration as Code (CasC) definitions for CloudBees CI, implemented using a GitOps approach.
It defines and manages:

CloudBees Operations Center (CJOC)

Managed Controllers

Authentication via Azure Entra ID (OIDC)

Authorization via CloudBees RBAC

Kubernetes-based deployments

All configuration is declarative, version-controlled, and applied automatically.

Table of Contents

. Overview

. Architecture

. Repository Structure

. Operations Center Configuration

. Managed Controller Configuration

. Authentication and Authorization

. Secrets Management

. GitOps Workflow

. Deployment

. Validation and Troubleshooting

. Conventions and Best Practices

Overview

CloudBees CI is managed entirely through CasC bundles stored in this repository.
The Operations Center acts as the control plane and governs authentication, authorization, and controller provisioning.
Managed Controllers inherit configuration from a shared base bundle and contain only team-specific definitions.

Key principles:

Git is the single source of truth

No UI-based configuration

No credentials stored in Git

Group-based access control

Clear separation of concerns

Architecture

Users
  ↓
Azure Entra ID (OIDC)
  ↓
CloudBees Operations Center (CJOC)
  ↓
Managed Controllers (Kubernetes)
  ↓
Build Agents (Kubernetes Pods)

Authentication is centralized in the Operations Center

Controllers inherit security and global policies

Teams manage only their own jobs and folders

Repository Structure
├── controllers
│   ├── base
│   │   ├── bundle.yaml
│   │   ├── jenkins.yaml
│   │   ├── plugin-catalog.yaml
│   │   ├── plugins.yaml
│   │   ├── rbac.yaml
│   │   └── variables.yaml
│   ├── team-alpha
│   │   ├── bundle.yaml
│   │   ├── items.yaml
│   │   └── variables.yaml
│   └── team-beta
│       ├── bundle.yaml
│       ├── items.yaml
│       └── variables.yaml
├── helm
│   └── values.yaml
├── operations-center
│   ├── bundle.yaml
│   ├── items.yaml
│   ├── jenkins.yaml
│   ├── plugins.yaml
│   ├── rbac.yaml
│   └── variables.yaml
└── README.md

Operations Center Configuration (operations-center/)

The Operations Center defines global behavior and governance.

Responsibilities

Authentication configuration (OIDC)

Authorization (CloudBees RBAC)

Managed controller provisioning

CasC bundle visibility and enforcement

Global security policies

Files
File	Description
bundle.yaml	Bundle descriptor and wiring
jenkins.yaml	System configuration and security
plugins.yaml	CAP-approved plugins only
rbac.yaml	Global RBAC configuration
items.yaml	Managed controller definitions
variables.yaml	Non-sensitive variables
Notes

Plugin catalogs are not supported for Operations Center bundles

Users and passwords are never defined here

All authentication is centralized

Managed Controller Configuration (controllers/)

Managed controllers are configured using a parent-child bundle model.

Base Bundle (controllers/base/)

The base bundle provides shared defaults for all controllers.

Responsibilities

Controller system defaults

Plugin definitions

Plugin catalogs for non-CAP plugins

Controller-level RBAC

Rules

Authentication is not defined here

Controllers inherit security from Operations Center

Plugin catalogs are allowed

Team Bundles (controllers/team-*)

Each team has its own child bundle.

Responsibilities

Jobs and pipelines

Folder structures

Team-specific variables

Teams do not manage:

Authentication

Global plugins

Global RBAC

Authentication and Authorization
Authentication

Implemented using Azure Entra ID

Integrated via OpenID Connect

Supports MFA and Conditional Access

Defined in:
------------------------------------
operations-center/jenkins.yaml
------------------------------------
Authorization

Managed using CloudBees Role-Based Access Control

Access is granted via external identity groups

No user identities are stored in Git

operations-center/rbac.yaml
controllers/base/rbac.yaml

----------------------------------------------------------------------
operations-center/rbac.yaml
controllers/base/rbac.yaml
----------------------------------------------------------------------
Secrets Management

Secrets are never committed to this repository.

Secrets are stored as Kubernetes Secrets

Examples include:

OIDC Client ID

OIDC Client Secret

Tenant ID

-------------------------------------------------
kubectl create secret generic cjoc-oidc-secrets \
  -n cjoc \
  --from-literal=OIDC_CLIENT_ID=xxxx \
  --from-literal=OIDC_CLIENT_SECRET=xxxx \
  --from-literal=OIDC_TENANT_ID=xxxx
-------------------------------------------------

GitOps Workflow

---------------------------------------------------
Change committed to Git
  ↓
Review and merge
  ↓
CasC Bundle Retriever fetches updates
  ↓
Validation is performed
  ↓
Configuration is applied or instance restarts
---------------------------------------------------

Validation Behavior

Errors block application

Warnings allow application with logs

Informational messages are logged only

Deployment

Operations Center is deployed and updated using Helm.

----------------------------------------------------
helm upgrade cloudbees-core cloudbees/cloudbees-core \
  -n cjoc \
  -f helm/values.yaml
-------------------------------------------------------

During startup:

CasC bundles are validated

Configuration is applied automatically

Controllers are provisioned if defined

Validation and Troubleshooting
View CasC validation logs
kubectl logs cjoc-0 -n cjoc | grep -i casc

OIDC-related issues
kubectl logs cjoc-0 -n cjoc | grep -i oidc

Common checks

Bundle structure and file references

Schema validation errors

Missing Kubernetes secrets

Plugin compatibility issues

Conventions and Best Practices

One CasC file per schema

No configuration via UI

No secrets in Git

Group-based access control only

Controllers inherit security from Operations Center

Changes applied incrementally

Change Management

All changes must be committed to Git

Configuration updates are applied through Helm

Rollbacks are performed via Git history

This repository provides a structured, secure, and maintainable approach to managing CloudBees CI at scale using Configuration as Code and GitOps principles.
