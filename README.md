![Header image](./images/header.jpg)

# PHP 5.6.40 Security Backport RPM

## 1. Overview

This repository provides PHP 5.6.40 RPM packages rebuilt from Remi Collet's [PHP 5.6 Security Backports](https://github.com/remicollet/php-src-security), with additional security patches based on Anton Barinov's [PHP2Shell Patches](https://github.com/Anton-Barinov/php2shell-patches) project.

The packages are provided for the following environments:

- EL6 x86_64
- EL7 x86_64
- EL8 x86_64

Two OpenSSL build variants are available, depending on the target environment.

**OpenSSL compatibility:**

EL6 and EL7 use OpenSSL 1.0 as the standard system version, while EL8 uses OpenSSL 1.1.

The `openssl10` variants are available for EL6 and EL7. The `openssl11` variants are available for EL6, EL7, and EL8. The PHP RPM packages do not replace the system OpenSSL installation.

**Available branches:**

| Branch | Target Environment | OpenSSL |
| --- | --- | --- |
| `php56-openssl10-el6-rpm` | EL6 x86_64 | OpenSSL 1.0 |
| `php56-openssl10-el7-rpm` | EL7 x86_64 | OpenSSL 1.0 |
| `php56-openssl11-el6-rpm` | EL6 x86_64 | OpenSSL 1.1 |
| `php56-openssl11-el7-rpm` | EL7 x86_64 | OpenSSL 1.1 |
| `php56-openssl11-el8-rpm` | EL8 x86_64 | OpenSSL 1.1 |

The packages address the following vulnerabilities:

- CVE-2026-109618
- CVE-2026-109619
- CVE-2026-115560
- CVE-2026-126714
- CVE-2026-128064
- CVE-2026-129289
- CVE-2026-129496
- CVE-2026-128988
- CVE-2026-150185
- CVE-2026-151070
- CVE-2026-150630
- CVE-2026-151113
- CVE-2026-150728
- CVE-2026-151083

## 2. Changes

- Based on Remi Collet's `PHP-5.6-security-backports` source code.
- Incorporated additional security patches from Anton Barinov's `php2shell-patches` project.
- Modified the SPEC file for compatibility with the respective EL environments and OpenSSL versions.
- The original Release number was retained to maintain version dependencies with related packages.

## 3. RPM Information

| Item | Value |
| --- | --- |
| PHP Version | 5.6.40 |
| Target Environments | EL6 / EL7 / EL8 x86_64 |
| OpenSSL Variants | OpenSSL 1.0 / OpenSSL 1.1 |
| Architecture | x86_64 |

The exact RPM Release number depends on the target environment and branch.

## 4. Installation

To reinstall an existing PHP 5.6.40 package using the RPM provided in this repository, use either of the following commands.

Using `yum`:

```bash
yum reinstall --disablerepo='*' <RPM_FILE>
```

Or using `rpm`:

```bash
rpm -Uvh --replacepkgs <RPM_FILE>
```

To test the transaction without installing the package, run:

```bash
rpm -Uvh --replacepkgs --test <RPM_FILE>
```

## 5. Repository Structure

- `RPMS/x86_64/` - Built binary RPM packages
- `SOURCES/` - PHP source code, patches, and configuration files
- `SPECS/` - RPM SPEC file
- `SRPMS/` - Source RPM package
- `SHA256SUMS` - SHA-256 checksums of the included files

## 6. References

- Anton Barinov's [PHP2Shell Patches](https://github.com/Anton-Barinov/php2shell-patches)

- Remi Collet's PHP 5.6 Security Backports
  - [OpenSSL 1.0](https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports)
  - [OpenSSL 1.1](https://github.com/remicollet/php-src-security/tree/PHP-5.6-security-backports-openssl11)

## 7. Disclaimer

This repository is intended for maintaining existing environments running PHP 5.6.40.

PHP 5.6 and RHEL/CentOS 6 and 7 are legacy versions. Additional security measures are required for the entire operating environment, including the operating system and PHP runtime.

The additional security patches documented in this repository specifically address the vulnerabilities listed above. They do not guarantee protection against other known or unknown vulnerabilities.

These patches are community-maintained backports and are not official PHP Group security releases.
