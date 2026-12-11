# Security Policy

**Project:** JobSiteCanvas  
**Policy Version:** 1.0.0  
**Last Updated:** December 11, 2026

## 1. Overview

Security is an important part of how we develop, operate, and maintain JobSiteCanvas.

JobSiteCanvas is a cloud-based application designed to help contractors and service professionals document job sites, create drawings, and manage information related to their work.

We recognize that our customers trust us with information about their businesses, customers, and properties. We take that responsibility seriously.

We welcome responsible security research and encourage anyone who discovers a potential vulnerability to report it privately so that we have an opportunity to investigate and address the issue.

This document describes our vulnerability reporting process, supported environments, and responsible disclosure expectations.

## 2. Supported Versions

JobSiteCanvas is delivered as a hosted Software-as-a-Service (SaaS) application.

Security updates are deployed to the hosted application rather than distributed as individually installed software versions.

| Environment | Security Support |
|---|---|
| Production application | Supported |
| Production administration console | Supported |
| Public website | Supported |
| Development and preview environments | Not publicly supported |
| Historical or discontinued versions | Not supported |
| Unauthorized or modified deployments | Not supported |

Security reports concerning the current production environment are welcome.

Development and preview environments are intended for internal testing and are not authorized targets for external security testing.

## 3. Reporting a Vulnerability

If you believe you have discovered a security vulnerability affecting JobSiteCanvas, please report it privately.

**Security Contact:** support@jobsitecanvas.com

**Email Subject:** Security Vulnerability Report - JobSiteCanvas

Please do not report security vulnerabilities through public GitHub issues, discussions, social media, or other public channels.

We ask that you provide sufficient information for us to understand and reproduce the issue.

### Information to Include

When submitting a report, please include:

- A description of the suspected vulnerability.
- The affected application component or URL.
- Steps required to reproduce the issue.
- The potential security impact.
- Any relevant screenshots, logs, or proof-of-concept information.
- Your contact information for follow-up questions.

Please do not include passwords, authentication tokens, private customer information, or other sensitive data unless we have established an appropriate secure method for sharing that information.

If the issue involves exposed credentials or sensitive information, describe the exposure without transmitting the actual secrets.

## 4. Responsible Disclosure Guidelines

We appreciate security researchers who act in good faith to help improve JobSiteCanvas.

To protect our customers and maintain service availability, we ask researchers to follow these guidelines.

### Permitted Activities

Researchers may:

- Review publicly accessible application behavior.
- Identify potential security weaknesses through non-destructive methods.
- Test vulnerabilities using accounts and information they own or are explicitly authorized to use.
- Submit detailed vulnerability reports privately.
- Cooperate with our team during investigation and remediation.

### Prohibited Activities

Researchers must not:

- Access, modify, or delete information belonging to other customers.
- Attempt to obtain credentials or authentication tokens belonging to other users.
- Conduct denial-of-service or resource-exhaustion attacks.
- Perform automated scanning that materially degrades service availability.
- Use social engineering, phishing, or physical intrusion.
- Introduce malware, ransomware, or other malicious software.
- Attempt to compromise infrastructure or third-party services outside the authorized scope.
- Exploit vulnerabilities beyond what is reasonably necessary to demonstrate their existence.
- Publicly disclose unremediated vulnerabilities without first coordinating with us.

If testing unexpectedly exposes customer information or provides unauthorized access, stop testing immediately and report the issue.

Discovery of a vulnerability does not grant permission to access additional systems or data.

## 5. Vulnerability Response Process

We aim to handle reported security vulnerabilities promptly and responsibly.

Our response process generally follows these stages:

### 5.1 Acknowledgment

We aim to acknowledge security reports within **three business days** of receipt.

An acknowledgment confirms that the report has been received. It does not necessarily mean that the reported issue has been verified.

### 5.2 Investigation

We will review the information provided and attempt to determine:

- Whether the reported vulnerability is reproducible.
- Which systems or application components are affected.
- Whether customer information could be exposed.
- The potential impact on confidentiality, integrity, or availability.
- Whether immediate mitigation is necessary.

We may contact the reporter for additional information.

### 5.3 Prioritization

Confirmed vulnerabilities will be prioritized based on their potential impact, exploitability, and exposure.

We generally use the following severity categories:

| Severity | General Description |
|---|---|
| Critical | Vulnerabilities that could result in widespread compromise, significant data exposure, or severe service impact. |
| High | Vulnerabilities that could enable unauthorized access, privilege escalation, or significant information disclosure. |
| Medium | Vulnerabilities with meaningful security implications but limited scope or exploitability. |
| Low | Vulnerabilities with minimal security impact or requiring unusual conditions to exploit. |

Severity classifications are determined through investigation and may change as additional information becomes available.

### 5.4 Remediation

Confirmed vulnerabilities will be addressed according to their assessed risk.

Remediation may include:

- Application code changes.
- Configuration updates.
- Dependency upgrades.
- Additional access restrictions.
- Temporary mitigation measures.
- Changes to monitoring or security controls.

Critical vulnerabilities may require immediate action, including temporary restrictions on affected functionality.

We do not guarantee specific remediation deadlines because the time required depends on the nature and complexity of the vulnerability.

### 5.5 Resolution and Follow-Up

When practical, we will notify the original reporter after the vulnerability has been addressed.

We may also provide information about the resolution or request additional verification.

Public disclosure of security issues will be evaluated based on the potential impact, customer risk, and whether disclosure could facilitate further exploitation.

## 6. Coordinated Vulnerability Disclosure

We support coordinated vulnerability disclosure.

Researchers are encouraged to allow a reasonable period for investigation and remediation before publishing technical details.

We request an initial **90-day coordination period** beginning when we acknowledge receipt of a sufficiently detailed report.

This period is a guideline rather than a guarantee that every vulnerability will be resolved within 90 days.

If additional time is necessary, we will attempt to communicate with the reporter and agree on an appropriate disclosure schedule.

We may request earlier or later disclosure depending on the circumstances, including active exploitation, customer exposure, or the availability of effective mitigations.

## 7. Security Practices

JobSiteCanvas incorporates security considerations into its software development and operational processes.

Our security practices include the following measures.

### 7.1 Application Security

We use automated security analysis during development to help identify potentially vulnerable code and insecure programming patterns.

Security findings are reviewed and addressed according to their assessed risk.

### 7.2 Dependency Management

We monitor application dependencies for known vulnerabilities.

Dependency updates are evaluated and incorporated into the development process to help reduce exposure to known security issues.

### 7.3 Credential Protection

We use automated checks intended to identify credentials and other secrets that may have been inadvertently included in source code.

Credentials and sensitive configuration information should not be committed to source control.

### 7.4 Deployment Controls

Application changes are subject to automated testing and security checks before deployment.

Production deployments follow a controlled release process intended to reduce the risk of introducing security vulnerabilities or operational problems.

### 7.5 Continuous Improvement

Security is an ongoing process.

We periodically review our development practices, dependencies, application configuration, and security controls as the platform evolves.

The measures described here are intended to reduce security risk but do not constitute a guarantee that the application is free from vulnerabilities.

## 8. Customer Data and Privacy

JobSiteCanvas is designed to support the handling of information related to customers, properties, and job sites.

We recognize the importance of protecting that information against unauthorized access, disclosure, alteration, and loss.

Security concerns involving customer information should be reported through the vulnerability reporting process described above.

For general questions about personal information, data handling, or privacy, contact:

**support@jobsitecanvas.com**

## 9. Third-Party Services

JobSiteCanvas relies on third-party software and services to support certain application functions.

Security vulnerabilities affecting third-party components may require coordination with the relevant vendor or service provider.

If you identify a vulnerability that affects JobSiteCanvas through a third-party integration, please report it to us so that we can evaluate the potential impact on our application and customers.

This policy does not authorize security testing against third-party infrastructure or services.

## 10. Security Research and Recognition

We appreciate the efforts of individuals who responsibly identify and report security vulnerabilities.

At this time, JobSiteCanvas does not operate a paid bug bounty program.

Submitting a vulnerability report does not establish eligibility for compensation or other rewards.

We may recognize researchers for meaningful contributions when appropriate and with their permission.

## 11. Policy Scope and Limitations

This policy provides guidance for responsible vulnerability reporting and coordinated disclosure.

It does not:

- Grant permission to access systems or information without authorization.
- Override applicable laws or contractual obligations.
- Establish a contractual relationship between JobSiteCanvas and security researchers.
- Guarantee immunity from legal action.
- Guarantee specific investigation or remediation timelines.
- Authorize testing against third-party systems.

We encourage good-faith research conducted within the boundaries described in this policy.

## 12. Contact

For security vulnerabilities:

**Email:** support@jobsitecanvas.com  
**Subject:** Security Vulnerability Report - JobSiteCanvas

For general support:

**Website:** [https://jobsitecanvas.com](https://jobsitecanvas.com)  
**Email:** support@jobsitecanvas.com

Please use private communication channels when reporting potentially sensitive security issues.
