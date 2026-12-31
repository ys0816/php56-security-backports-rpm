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

**Security fixes:**

| CVE ID | Publication Date | CVSS v4.0 | Description |
| --- | --- | ---: | --- |
| CVE-2026-109618 | Oct 21, 2026 | 9.2 (Critical) | PHP2Shell - Remote code execution via memory corruption during out-of-memory handling. |
| CVE-2026-109619 | Oct 21, 2026 | 9.2 (Critical) | PHP2Shell - Remote code execution via stale global state (use-after-free). |
| CVE-2026-115560 | Nov 19, 2026 | 9.2 (Critical) | Remote code execution via session upload progress deserialization mismatch. |
| CVE-2026-126714 | Nov 19, 2026 | 9.2 (Critical) | PHPAfterShell - Remote code execution via partially overwritten session files. |
| CVE-2026-128064 | Nov 19, 2026 | 8.2 (High) | Sensitive data exposure via plaintext transmission when using mixed-case HTTPS and FTPS schemes. |
| CVE-2026-129289 | Nov 19, 2026 | 9.2 (Critical) | PHP-FPM request smuggling via unread HTTP request bodies. |
| CVE-2026-129496 | Nov 19, 2026 | 9.2 (Critical) | Remote code execution via use-after-free in the timezone cache. |
| CVE-2026-128988 | Dec 17, 2026 | 9.2 (Critical) | OS command injection via shell escaping bypass with legacy multibyte encodings. |
| CVE-2026-150185 | Dec 17, 2026 | 8.7 (High) | Denial of service via stale multibyte conversion state in ZTS builds. |
| CVE-2026-151070 | Dec 17, 2026 | 9.3 (Critical) | SQL injection via MySQL string escaping bypass with the GB18030 charset. |
| CVE-2026-150630 | Dec 17, 2026 | 9.2 (Critical) | Memory corruption in the PHP Apache module after an included script is aborted. |
| CVE-2026-151113 | Dec 17, 2026 | 9.2 (Critical) | Use-after-free in the PHP Apache module during internal redirects. |
| CVE-2026-150728 | Dec 17, 2026 | 6.3 (Medium) | Information disclosure of file and directory existence via session path traversal. |
| CVE-2026-151083 | Dec 17, 2026 | 6.9 (Medium) | Information disclosure via out-of-bounds reads in the MySQL native driver (mysqlnd). |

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
