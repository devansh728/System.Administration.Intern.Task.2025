
# Task 1: Initial Server Provisioning and Hardening

## Pre Steps that I took

1. Fork and clone the System-Administrator-task repository by FOSSEE.
2. Created a new branch for work and will commit all changes to it.

---

## Steps Overview

### 1. Create a DigitalOcean Droplet
    - Goneed to the DigitalOcean Control Panel.
    - Click **Create Droplet**.
    - Selected **Rocky Linux 10** as the operating system.
    - Choosen the smallest available plan ( Basic).
    - Enable **IPv6**.
    - Under **Authentication**, added a new public SSH key.
    - Finalize and created the droplet.

### 2. SSH Into the Droplet as Root
    - Using the following command:
      ```sh
      ssh root@<droplet_ip>
      ```

### 3. Created a Non-root User & Configure SSH
    - Added a new user with sudo privileges.
    - Updated the SSH configuration for enhanced security (disable root login).

### 4. Set Up Firewall Rules
    - Configure firewall (e.g., using `firewalld` or `ufw`) to allow only necessary ports.

### 5. System Update & Minimal Install
    - Updated the system and install only essential packages.

### 6. Enabled Monitoring in DigitalOcean Dashboard
    - Activate monitoring to track RAM, CPU, and disk usage.
    - Set up automatic graphing and alerts.

---

## Process Flow Diagram

```mermaid
graph TD
     A[Start] --> B[Create DigitalOcean Droplet]
     B --> C[Add SSH Key & Configure OS]
     C --> D[SSH as Root]
     D --> E[Create Non-root User]
     E --> F[Configure SSH & Firewall]
     F --> G[System Update & Minimal Install]
     G --> H[Enable Monitoring]
     H --> I[End]

     style A fill:#f9f,stroke:#333,stroke-width:2px
     style I fill:#bbf,stroke:#333,stroke-width:2px
```

---

## Security Best Practices to Took by Everyone

- Use SSH key-based authentication only (disable password login).
- Operate as a non-root user for daily tasks.
- Restrict SSH and other services to trusted IPs if possible.
- Keep the system updated regularly.
- Monitor system resources and set up alerts for anomalies.
