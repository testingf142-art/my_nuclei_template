# Custom Nuclei Template Collection

This repository contains a curated collection of Nuclei templates for bug bounty hunting and penetration testing. These templates are designed to be unique, valid, and high-impact.

## Structure

- **cves/**: Templates for specific Common Vulnerabilities and Exposures.
- **vulnerabilities/**: Generic vulnerability detection (XSS, SQLi, LFI, etc.).
- **misconfiguration/**: Detection of server and application misconfigurations.
- **exposures/**: Sensitive file and information exposures.

## Usage

To use these templates with Nuclei:

```bash
nuclei -t nuclei-templates/ -u <target>
```

## Current Collection

### Vulnerabilities
- **XSS**: Generic Reflected XSS
- **SQL Injection**: Time-Based & Error-Based
- **LFI**: Generic Local File Inclusion
- **Open Redirect**: Generic Open Redirect
- **SSRF**: Generic Server-Side Request Forgery (OAST)
- **SSTI**: Generic Server-Side Template Injection
- **XXE**: Generic XML External Entity

### Misconfigurations
- **CORS**: Arbitrary Origin Reflection
- **Spring Boot**: Actuator Endpoints
- **Auth Bypass**: 403 Bypass via Headers & Path Manipulation
- **Debug Mode**: Enabled Debuggers (Django, Rails, Flask)
- **Subdomain Takeover**: Signatures for S3, Heroku, etc.
- **Default Credentials**: Basic Auth Check (Tomcat, Jenkins)

### Exposures
- **Sensitive Files**: .env file exposure
- **Version Control**: .git/config exposure
- **Information**: Stack Traces & Swagger UI

### CVEs
- **CVE-2021-41773**: Apache 2.4.49 Path Traversal
- **CVE-2021-44228**: Log4j Remote Code Execution

## Workflows

You can run a comprehensive scan using the included workflow:

```bash
nuclei -w nuclei-templates/workflows/critical-scan.yaml -u <target>
```

## Configuration & Wordlists

An optimized configuration file and a high-impact wordlist are included.

**Using the Config:**
```bash
nuclei -config nuclei-templates/config.yaml -t nuclei-templates/ -u <target>
```

**Using the Wordlist (for fuzzing templates):**
Some templates may require a wordlist. You can pass it via the command line if needed, though most templates here are self-contained or use built-in payloads.
```bash
nuclei -t nuclei-templates/ -u <target> -var wordlist=nuclei-templates/wordlists/fuzz.txt
```
