# Deployment Guide

## Status

Production deployment has not been selected or configured.

## Deployment principles

- Separate development, staging, and production environments.
- Keep secrets outside source control.
- Use least-privilege service identities.
- Apply database migrations through a controlled process.
- Enable backups and test restoration.
- Use HTTPS and secure cookie settings.
- Monitor availability and application errors without logging sensitive data.

## Cost control

No paid infrastructure should be provisioned without an explicit cost review
and user approval.

Cloud Shell is for development only and is not the production environment.
