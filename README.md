# Secure WordPress Infrastructure and Linux Web Application Lab

## Project Overview

This educational proof-of-concept documents the deployment of a small, multi-VM Linux web environment. The lab combines a containerized Ghost application behind an Nginx reverse proxy with a separate Ubuntu LAMP server hosting WordPress. It also records selected WordPress hardening steps and the evidence used to validate them.

The project is presented as a hands-on infrastructure and documentation exercise, not as a production-ready reference architecture. The source report includes classroom instructions, troubleshooting notes, and unfinished template sections; this README identifies only work supported by the report.

## Objectives

- Build a segmented lab network for multiple Linux servers.
- Deploy Ghost in Docker on Rocky Linux.
- Configure Nginx as a reverse proxy for the Ghost application.
- Build an Ubuntu LAMP stack with Apache, MySQL, and PHP.
- Install and configure WordPress with a dedicated database and database user.
- Apply and validate selected file-level protections for WordPress.
- Produce implementation and audit-style documentation with screenshots.

## Environment and Architecture

```text
Isolated lab network (10.10.229.0/24)
|
+-- Firewall/router VM (lab gateway)
+-- Rocky Linux 8: Docker + Ghost container
+-- Rocky Linux 8: Nginx reverse proxy
`-- Ubuntu: Apache + MySQL + PHP + WordPress
```

The report documents SSH-based administration and browser validation from systems inside the isolated virtual environment. Specific host addresses and names remain in the original evidence for lab reproducibility; they are not public production assets.

## Tools and Technologies

- Rocky Linux 8 and Ubuntu Linux
- Docker Engine and a Ghost container
- Nginx reverse proxy
- Apache HTTP Server
- MySQL
- PHP and supporting modules
- WordPress
- OpenSSH, Git, and Linux administration utilities
- UFW and Linux file ownership/permission controls

## Implementation Summary

1. Prepared the Rocky Linux and Ubuntu virtual machines and assigned their roles on the custom network.
2. Installed Docker and launched a Ghost container on the Docker host.
3. Installed Nginx on a second Rocky Linux host, configured the reverse-proxy path, and reloaded the service.
4. Installed Apache, MySQL, PHP, and required PHP modules on Ubuntu.
5. Created a WordPress database and dedicated local database account, then granted access to that database.
6. Installed WordPress under the Apache web root, assigned web-service ownership, enabled Apache rewrite support, and completed the browser-based WordPress setup.
7. Applied selected WordPress file protections and documented validation evidence.

## Security Controls Demonstrated

- **Service separation:** Docker/Ghost, reverse proxy, and WordPress/LAMP functions were placed on separate virtual machines.
- **Database separation of duties:** WordPress used a dedicated database and application account rather than the database root account.
- **File ownership and permissions:** WordPress content was assigned to the web-service account, and the report documents permission changes for directories and files.
- **Configuration-file protection:** `wp-config.php` was moved above the public web root and its new location was verified.
- **Web access restrictions:** An `.htaccess` rule was added under the cloned repository metadata directory to deny web access.
- **Host firewall configuration:** The Ubuntu host was configured to allow the Apache web profile for HTTP/HTTPS traffic.

## Documented Limitations

- The application-layer firewall section remains an uncompleted assignment template, so this repository does **not** claim that a WordPress firewall plugin was installed or validated.
- The report records disabling SELinux and `firewalld` on the Rocky Linux systems for the classroom exercise. A production deployment should keep mandatory access control and host firewalls enabled, permitting only required traffic.
- One Docker version-check command produced an error, and the report contains several command or documentation inconsistencies. These are retained in the original report as learning evidence rather than represented here as successful validation.
- Production hardening should also include TLS, secret management, patching, backups, monitoring, least-privilege database grants, and removal of repository metadata from the web root.

## Skills Demonstrated

- Linux server administration and service management
- Multi-system network planning
- Container deployment
- Reverse-proxy configuration
- LAMP and WordPress deployment
- Database provisioning and access control
- File permission and ownership management
- Technical documentation and evidence-based validation
- Identification of security gaps and production-hardening requirements

## Lessons Learned

- End-to-end validation is as important as installation: services, routes, permissions, and application access each require separate checks.
- Separating application roles makes data flows and trust boundaries easier to understand and secure.
- Configuration evidence should distinguish successful commands from errors and incomplete steps.
- Controls disabled for troubleshooting in a lab must be restored or replaced before an environment can be considered production-ready.

## Repository Structure

```text
.
|-- README.md
`-- docs/
    `-- Secure-WordPress-Infrastructure-and-Linux-Web-Application-Lab.pdf
```

## Project Documentation

The full implementation report, including screenshots and command evidence, is available in [docs/Secure-WordPress-Infrastructure-and-Linux-Web-Application-Lab.pdf](docs/Secure-WordPress-Infrastructure-and-Linux-Web-Application-Lab.pdf).

## Lab Disclaimer

This project was completed in an isolated educational virtual-machine environment. Any credentials, usernames, hostnames, IP addresses, email-style identifiers, or other system details visible in the PDF belong only to disposable lab systems and must not be reused. Password values are intentionally not repeated in this README.
