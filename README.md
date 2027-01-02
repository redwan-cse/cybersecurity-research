<div align="center">

# 🛡️ Cybersecurity Research & Detection Engineering Artifacts

### Production-Grade Threat Models, Sigma Rules, Falco Policies & Blue Team Hardening Artifacts
Companion to the research publications on [blogs.redwan.work](https://blogs.redwan.work/)

[![Publication](https://img.shields.io/badge/Research_Blog-blogs.redwan.work-00DC82?style=for-the-badge&logo=blogger)](https://blogs.redwan.work)
[![Portfolio](https://img.shields.io/badge/Author-redwan.work-0A66C2?style=for-the-badge&logo=google-chrome)](https://redwan.work)
[![LinkedIn](https://img.shields.io/badge/Connect-redwancse-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/redwancse)

---

</div>

## 📌 About This Repository

This repository hosts official detection artifacts, Sigma YAML rules, Falco policies, and blue team mitigation configurations accompanying the in-depth offensive and defensive research published on **[blogs.redwan.work](https://blogs.redwan.work/)**.

Every research entry follows **The Rule of Pairs**:
- **⚔️ Attack Mechanics / Threat Model**: Root-cause analysis, memory corruption, protocol abuse primitives, and exploit chains.
- **🛡️ Blue Team Defense / Hardening**: Production detection telemetry, Sysmon / Event ID mappings, Sigma rules, and kernel policies.

---

## 🔥 Featured & High-Priority Research

| Date | Topic / Focus | Threat Model & Exploitation Mechanics | Blue Team Hardening & Detection Guide |
|---|---|---|---|
| 2026-10 | **LiteLLM AI Gateway** | [LiteLLM: Deconstructing AI Gateway MCP RCE Chain](https://blogs.redwan.work/2026/10/litellm-deconstructing-ai-gateway-mcp.html) | [Hardening LiteLLM AI Gateway: Blue Team Guide](https://blogs.redwan.work/2026/10/hardening-litellm-ai-gateway-blue-team.html) |
| 2026-10 | **Active Directory PKI** | [AD CS ESC8: Deconstructing NTLM Relay to Web Enrollment](https://blogs.redwan.work/2026/10/ad-cs-esc8-deconstructing-ntlm-relay-to.html) | [Hardening AD CS Web Enrollment: Defense Guide](https://blogs.redwan.work/2026/10/hardening-ad-cs-web-enrollment-blue.html) |
| 2026-10 | **Federated Identity** | [Golden SAML: Deconstructing ADFS Token Forgery](https://blogs.redwan.work/2026/10/golden-saml-deconstructing-adfs-token.html) | [Hardening AD FS: Blue Team Golden SAML Defense](https://blogs.redwan.work/2026/10/hardening-ad-fs-blue-team-golden-saml.html) |
| 2026-10 | **Linux Kernel Privilege Escalation** | [Linux Kernel Dirty Pipe: Page Cache Overwrite](https://blogs.redwan.work/2026/10/linux-kernel-dirty-pipe-deconstructing.html) | [Hardening Linux Against Dirty Pipe: Blue Team Guide](https://blogs.redwan.work/2026/10/hardening-linux-against-dirty-pipe-blue.html) |
| 2026-09 | **Linux Kernel eBPF** | [Linux Kernel eBPF: Verifier Logic Flaws](https://blogs.redwan.work/2026/09/linux-kernel-ebpf-deconstructing.html) | [Hardening Linux Kernel eBPF: Blue Team Guide](https://blogs.redwan.work/2026/09/hardening-linux-kernel-ebpf-blue-team.html) |
| 2026-09 | **Cloud IAM (GCP)** | [GCP IAM: Service Account Impersonation Deep-Dive](https://blogs.redwan.work/2026/09/gcp-iam-service-account-impersonation.html) | [Hardening GCP Service Accounts: Blue Team Guide](https://blogs.redwan.work/2026/09/hardening-gcp-service-accounts-blue.html) |
| 2026-09 | **Active Directory Replication** | [Active Directory DCSync: MS-DRSR Architecture](https://blogs.redwan.work/2026/09/active-directory-dcsync-deconstructing.html) | [Hardening Active Directory: DCSync Defense Guide](https://blogs.redwan.work/2026/09/hardening-active-directory-blue-team_0958470769.html) |

---

## 📚 Complete Permanent Research Catalog

<!-- RESEARCH-CATALOG-START -->
| Date | Research Publication | Category | Full Technical Writeup |
|---|---|---|---|
| 2027-01-02 | **CVE-2026-159651: Anacron Supply-Chain Backdoor** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2027/01/cve-2026-159651-anacron-supply-chain.html) |
| 2027-01-01 | **CVE-2026-145930: Dirty Wrap kTLS Kernel Escape** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2027/01/cve-2026-145930-dirty-wrap-ktls-kernel.html) |
| 2026-12-31 | **CVE-2026-127227 Defense: Keycloak SSO Hardening** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2027/01/cve-2026-127227-defense-keycloak-sso.html) |
| 2026-12-31 | **CVE-2026-127227: Keycloak Broker SSO Takeover** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-127227-keycloak-broker-sso.html) |
| 2026-12-30 | **CVE-2026-159194 Defense: Forgejo CI Hardening** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-159194-defense-forgejo-ci.html) |
| 2026-12-30 | **CVE-2026-160651 Defense: sshpiper K8s Hardening** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-160651-defense-sshpiper-k8s.html) |
| 2026-12-29 | **pymilvus 3.0.6 PyPI Attack: Bot & Pipeline Abuse** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/pymilvus-306-pypi-attack-bot-pipeline.html) |
| 2026-12-29 | **CVE-2026-160651: sshpiper K8s SSH Auth Bypass** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-160651-sshpiper-k8s-ssh-auth.html) |
| 2026-12-29 | **CVE-2026-160675 Defense: Magic & MCP Hardening** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-160675-defense-magic-mcp.html) |
| 2026-12-28 | **CVE-2026-160675: Magic MCP Root Takeover Flaw** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-160675-magic-mcp-root-takeover.html) |
| 2026-12-27 | **CVE-2026-156441 Defense: CatDV Recovery Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-156441-defense-catdv-recovery.html) |
| 2026-12-27 | **CVE-2026-156441: CatDV Zero-Day DFIR Analysis** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-156441-catdv-zero-day-dfir.html) |
| 2026-12-26 | **CVE-2026-138442 Defense: ServiceNow Hardening** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-138442-defense-servicenow.html) |
| 2026-12-26 | **CVE-2026-138442: ServiceNow Zero-Day & KEV Brief** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-138442-servicenow-zero-day-kev.html) |
| 2026-12-25 | **CVE-2026-145930 Defense: Dirty Wrap Hardening** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-145930-defense-dirty-wrap.html) |
| 2026-12-25 | **CVE-2026-145930: Dirty Wrap Linux kTLS Root Flaw** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-145930-dirty-wrap-linux-ktls.html) |
| 2026-12-24 | **CVE-2026-132566 Defense: Kerberos DC Hardening** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-132566-defense-kerberos-dc.html) |
| 2026-12-24 | **CVE-2026-132566: Windows Kerberos RCE Analysis** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-132566-windows-kerberos-rce.html) |
| 2026-12-23 | **pymilvus 3.0.6 Defense: PyPI Pipeline Hardening** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/pymilvus-306-defense-pypi-pipeline.html) |
| 2026-12-23 | **CVE-2026-153060 Defense: K8s CAPZ & Azure Hardening** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-153060-defense-k8s-capz-azure.html) |
| 2026-12-22 | **CVE-2026-153060: Kubernetes CAPZ Azure Key Theft** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-153060-kubernetes-capz-azure.html) |
| 2026-12-21 | **LiteLLM Proxy Defense: AI Gateway Key Hardening** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/litellm-proxy-defense-ai-gateway-key.html) |
| 2026-12-21 | **LiteLLM Proxy Security: 5 Flaws & Key Theft Risk** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/litellm-proxy-security-5-flaws-key.html) |
| 2026-12-20 | **CVE-2026-145717 Defense: BIG-IP APM Hardening** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-145717-defense-big-ip-apm.html) |
| 2026-12-19 | **CVE-2026-142748 Defense: IIS & ASP.NET Hardening** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-142748-defense-iis-aspnet.html) |
| 2026-12-19 | **CVE-2026-142748: NemesIIS Worm & ASP.NET RCE Chain** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-142748-nemesiis-worm-aspnet.html) |
| 2026-12-18 | **CVE-2026-52910 Defense: Linux Kernel BPF Hardening** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-52910-defense-linux-kernel-bpf.html) |
| 2026-12-18 | **CVE-2026-52910: Linux Kernel cBPF Reuseport UAF** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-52910-linux-kernel-cbpf.html) |
| 2026-12-17 | **CVE-2026-123903 Defense: vCenter & vmdir Hardening** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-123903-defense-vcenter-vmdir.html) |
| 2026-12-17 | **CVE-2026-123903: vCenter vmdir LDAP Auth Bypass** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-123903-vcenter-vmdir-ldap-auth.html) |
| 2026-12-16 | **CVE-2026-140097 Defense: Vite Dev Server Hardening** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-140097-defense-vite-dev-server.html) |
| 2026-12-16 | **CVE-2026-142748 Defense: NemesIIS IIS & ASP.NET Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-142748-defense-nemesiis-iis.html) |
| 2026-12-16 | **CVE-2026-140097: Vite Dev Server RCE & Havoc C2** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-140097-vite-dev-server-rce.html) |
| 2026-12-16 | **CVE-2026-126533 Defense: Kubernetes Hardening Guide** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-126533-defense-kubernetes.html) |
| 2026-12-15 | **CVE-2026-126533: Kubernetes Control Plane Exploit** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-126533-kubernetes-control.html) |
| 2026-12-14 | **CVE-2026-144435 Defense: F5 AI Guardrails Hardening** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-144435-defense-f5-ai.html) |
| 2026-12-14 | **CVE-2026-144435: F5 AI Guardrails SSRF Exploit** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-144435-f5-ai-guardrails-ssrf.html) |
| 2026-12-13 | **CVE-2026-147577 Defense: FortiManager Hardening** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-147577-defense-fortimanager.html) |
| 2026-12-13 | **CVE-2026-147577: FortiManager Auth Bypass & DFIR** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-147577-fortimanager-auth.html) |
| 2026-12-12 | **CVE-2026-145717 Defense: F5 BIG-IP APM Hardening** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-145717-defense-f5-big-ip-apm.html) |
| 2026-12-12 | **CVE-2026-145717: F5 BIG-IP APM TMM Eval Injection** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-145717-f5-big-ip-apm-tmm-eval.html) |
| 2026-12-11 | **CVE-2026-142748: NemesIIS IIS & ASP.NET RCE Chain** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-142748-nemesiis-iis-aspnet-rce.html) |
| 2026-12-11 | **HCSEC-2026-64: HashiCorp CI Breach Exposes Signing Keys** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/hcsec-2026-64-hashicorp-ci-breach.html) |
| 2026-12-10 | **CVE-2026-20961 Defense: Entra Connect & Sync Hardening** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-20961-defense-entra-connect.html) |
| 2026-12-10 | **CVE-2026-20961: Entra Connect Syncjacking Exploit** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/cve-2026-20961-entra-connect.html) |
| 2026-12-09 | **HCSEC-2026-64 Defense: Terraform & CI/CD Hardening** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/hcsec-2026-64-defense-terraform-cicd.html) |
| 2026-12-09 | **Apache mod_http2 CVE-2026-119618 Defense: 2.4.71** | `Cloud & Infra Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/apache-modhttp2-cve-2026-119618-defense.html) |
| 2026-12-08 | **SAP SAML2 CVE-2026-120017: NetWeaver Auth Bypass** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/sap-saml2-cve-2026-120017-netweaver.html) |
| 2026-12-08 | **Apache mod_http2 CVE-2026-119618: HTTP/2 Race RCE** | `Cloud & Infra Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/apache-modhttp2-cve-2026-119618-http2.html) |
| 2026-12-07 | **Docker Sandboxes CVE-2026-136998 Defense: Proxy & Kits** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/docker-sandboxes-cve-2026-136998.html) |
| 2026-12-07 | **Docker Sandboxes CVE-2026-136998: AI Key Proxy Leak** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/docker-sandboxes-cve-2026-136998-ai-key.html) |
| 2026-12-06 | **Azure APIM CVE-2026-139934 Defense: Keys & VNet** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/azure-apim-cve-2026-139934-defense-keys.html) |
| 2026-12-06 | **Azure APIM CVE-2026-139934: Classic Tier & DFIR** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/azure-apim-cve-2026-139934-classic-tier.html) |
| 2026-12-05 | **Rejetto HFS CVE-2026-61500 Defense: Key & Relay** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/rejetto-hfs-cve-2026-61500-defense-key.html) |
| 2026-12-05 | **Rejetto HFS CVE-2026-61500: PRNG Key Recovery & Relay** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/rejetto-hfs-cve-2026-61500-prng-key.html) |
| 2026-12-04 | **Linux Kernel CVE-2026-139281 Defense: IPv6 & nftables** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/linux-kernel-cve-2026-139281-defense.html) |
| 2026-12-04 | **Linux Kernel CVE-2026-139281: IPv6 Conntrack Bypass** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/linux-kernel-cve-2026-139281-ipv6.html) |
| 2026-12-03 | **SAP SAML2 CVE-2026-120017 Defense: Proxy & Trust** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/sap-saml2-cve-2026-120017-defense-proxy.html) |
| 2026-12-03 | **wfx-loot Defense: GitHub Actions & IAM Hardening** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/wfx-loot-defense-github-actions-iam.html) |
| 2026-12-02 | **wfx-loot GitHub Actions: CI Secret Stealer & Persistence** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/wfx-loot-github-actions-ci-secret.html) |
| 2026-12-01 | **GeoServer CVE-2026-129243 Defense: WFS & Key Guide** | `Cloud & Infra Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/geoserver-cve-2026-129243-defense-wfs.html) |
| 2026-12-01 | **GeoServer CVE-2026-129243: Prefixed WFS RCE Chain** | `Cloud & Infra Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/12/geoserver-cve-2026-129243-prefixed-wfs.html) |
| 2026-11-30 | **MONAI Label CVE-2026-133968: AI Path Traversal RCE** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/monai-label-cve-2026-133968-ai-path.html) |
| 2026-11-29 | **Outlook CVE-2026-124194 Defense: NTLM & EPA Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/outlook-cve-2026-124194-defense-ntlm.html) |
| 2026-11-29 | **Mitel MiCollab CVE-2026-133323 Defense: UC & WAF** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/mitel-micollab-cve-2026-133323-defense.html) |
| 2026-11-28 | **Mitel MiCollab CVE-2026-133323: AWV Command RCE** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/mitel-micollab-cve-2026-133323-awv.html) |
| 2026-11-27 | **Linux KVM CVE-2026-99312 Defense: SVM & Host Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/linux-kvm-cve-2026-99312-defense-svm.html) |
| 2026-11-27 | **Linux KVM CVE-2026-99312: AMD Nested SVM Escape** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/linux-kvm-cve-2026-99312-amd-nested-svm.html) |
| 2026-11-27 | **SonicWall CVE-2026-19868 Defense: SAML & IdP Hunt** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/sonicwall-cve-2026-19868-defense-saml.html) |
| 2026-11-26 | **SonicWall CVE-2026-19868: SAML & MFA Auth Bypass** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/sonicwall-cve-2026-19868-saml-mfa-auth.html) |
| 2026-11-26 | **Java4Shell CVE-2026-114938 Defense: JVM & CI/CD** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/java4shell-cve-2026-114938-defense-jvm.html) |
| 2026-11-25 | **Java4Shell CVE-2026-114938: Jenkins & OpenJDK RCE** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/java4shell-cve-2026-114938-jenkins.html) |
| 2026-11-25 | **Langflow CVE-2026-93680 Defense: MCP & Sandbox Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/langflow-cve-2026-93680-defense-mcp.html) |
| 2026-11-25 | **NGINX2Root CVE-2026-123007 Defense: HTTP/2 & K8s** | `Cloud & Infra Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/nginx2root-cve-2026-123007-defense.html) |
| 2026-11-24 | **NGINX2Root CVE-2026-123007: HTTP/2 Integer Underflow** | `Cloud & Infra Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/nginx2root-cve-2026-123007-http2.html) |
| 2026-11-24 | **Langflow CVE-2026-93680: MCP Auth Bypass & RCE** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/langflow-cve-2026-93680-mcp-auth-bypass.html) |
| 2026-11-22 | **vCenter CVE-2026-123890 Defense: vmdir & STS Hardening** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/vcenter-cve-2026-123890-defense-vmdir.html) |
| 2026-11-22 | **VMware vCenter CVE-2026-123890: vmdir SRP-6a Bypass** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/vmware-vcenter-cve-2026-123890-vmdir.html) |
| 2026-11-21 | **Ivanti CVE-2025-0282 Defense: RESURGE & ICT Hardening** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/ivanti-cve-2025-0282-defense-resurge.html) |
| 2026-11-21 | **Ivanti Connect Secure CVE-2025-0282: IF-T/TLS RCE** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/ivanti-connect-secure-cve-2025-0282-if.html) |
| 2026-11-20 | **Linux nf_tables Defense: CVE-2024-1086 Hardening** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/linux-nftables-defense-cve-2024-1086.html) |
| 2026-11-20 | **Linux Kernel CVE-2024-1086: nf_tables Double-Free** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/linux-kernel-cve-2024-1086-nftables.html) |
| 2026-11-19 | **LDAPNightmare Defense: CVE-2024-49113 Hardening** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/ldapnightmare-defense-cve-2024-49113.html) |
| 2026-11-19 | **HashiCorp Vault CVE-2025-6000: Audit Plugin RCE** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/hashicorp-vault-cve-2025-6000-audit.html) |
| 2026-11-19 | **LDAPNightmare CVE-2024-49113: DC Zero-Click Exploit** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/ldapnightmare-cve-2024-49113-dc-zero.html) |
| 2026-11-18 | **GitHub Actions Defense: CVE-2025-30066 Hardening** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/github-actions-defense-cve-2025-30066.html) |
| 2026-11-18 | **GitHub Actions CVE-2025-30066: Tag Hijack RCE** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/github-actions-cve-2025-30066-tag.html) |
| 2026-11-17 | **HashiCorp Vault Defense: CVE-2025-6000 Hardening** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/hashicorp-vault-defense-cve-2025-6000.html) |
| 2026-11-17 | **vLLM Defense: CVE-2024-11041 Pickle Hardening Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/vllm-defense-cve-2024-11041-pickle.html) |
| 2026-11-17 | **Linux Kernel KSMBD: CVE-2022-47939 Kernel RCE Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/linux-kernel-ksmbd-cve-2022-47939.html) |
| 2026-11-16 | **vLLM CVE-2024-11041: MessageQueue Pickle RCE Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/vllm-cve-2024-11041-messagequeue-pickle.html) |
| 2026-11-15 | **BYOVD Defense: Kernel Callback & Driver Hardening** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/byovd-defense-kernel-callback-driver.html) |
| 2026-11-15 | **Windows BYOVD: Kernel Callback Blinding Forensics** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/windows-byovd-kernel-callback-blinding.html) |
| 2026-11-14 | **FortiManager Defense: CVE-2024-47575 Hardening Guide** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/fortimanager-defense-cve-2024-47575.html) |
| 2026-11-14 | **FortiManager CVE-2024-47575: FortiJump RCE Analysis** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/fortimanager-cve-2024-47575-fortijump.html) |
| 2026-11-13 | **Linux KSMBD Defense: CVE-2022-47939 Hardening Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/linux-ksmbd-defense-cve-2022-47939.html) |
| 2026-11-13 | **AD CS Defense: ESC13 OID Group Link Hardening Guide** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/ad-cs-defense-esc13-oid-group-link.html) |
| 2026-11-12 | **AD CS ESC13: OID Group Link Privilege Escalation** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/ad-cs-esc13-oid-group-link-privilege.html) |
| 2026-11-11 | **Docker Defense: CVE-2024-41110 AuthZ Hardening Guide** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/docker-defense-cve-2024-41110-authz.html) |
| 2026-11-11 | **Docker Engine CVE-2024-41110: AuthZ Plugin Bypass** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/docker-engine-cve-2024-41110-authz.html) |
| 2026-11-10 | **LlamaIndex Defense: CVE-2024-3098 Hardening Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/llamaindex-defense-cve-2024-3098.html) |
| 2026-11-09 | **LlamaIndex CVE-2024-3098: PandasQueryEngine RCE Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/llamaindex-cve-2024-3098.html) |
| 2026-11-08 | **Process Hollowing Defense: Memory Hardening Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/process-hollowing-defense-memory.html) |
| 2026-11-08 | **Process Hollowing Forensics: PEB & VAD Memory Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/process-hollowing-forensics-peb-vad.html) |
| 2026-11-07 | **PAN-OS CVE-2024-3400: GlobalProtect Command Injection** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/pan-os-cve-2024-3400-globalprotect.html) |
| 2026-11-06 | **Linux io_uring Defense: CVE-2024-0582 Hardening Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/linux-iouring-defense-cve-2024-0582.html) |
| 2026-11-06 | **Linux Kernel CVE-2024-0582: io_uring UAF Exploitation** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/linux-kernel-cve-2024-0582-iouring-uaf.html) |
| 2026-11-05 | **Windows Token Impersonation: SeImpersonate Guide** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/windows-token-impersonation_01887566752.html) |
| 2026-11-04 | **BuildKit Defense: CVE-2024-23651 Hardening Guide** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/buildkit-defense-cve-2024-23651.html) |
| 2026-11-04 | **BuildKit CVE-2024-23651: Mount Cache Container Breakout** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/buildkit-cve-2024-23651-mount-cache.html) |
| 2026-11-03 | **Flowise AI Defense: CVE-2024-58351 Hardening Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/flowise-ai-defense-cve-2024-58351.html) |
| 2026-11-03 | **AWS ECS Defense: Task Definition Hardening Guide** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/aws-ecs-defense-task-definition.html) |
| 2026-11-03 | **AWS ECS Privilege Escalation: Task Definition Overrides** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/aws-ecs-privilege-escalation-task.html) |
| 2026-11-02 | **Flowise AI CVE-2024-58351: overrideConfig Agent RCE** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/flowise-ai-cve-2024-58351.html) |
| 2026-11-02 | **Windows Token Defense: SeImpersonate Hardening Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/windows-token-defense-seimpersonate.html) |
| 2026-11-01 | **Hardening Windows Services: Blue Team Defense Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/hardening-windows-services-blue-team.html) |
| 2026-11-01 | **Windows Token Impersonation: Deconstructing SeImpersonatePrivilege** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/windows-token-impersonation.html) |
| 2026-10-31 | **Hardening F5 BIG-IP TMUI: Blue Team Defense Guide** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/11/hardening-f5-big-ip-tmui-blue-team.html) |
| 2026-10-31 | **F5 BIG-IP TMUI: Deconstructing AJP Smuggling RCE** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/f5-big-ip-tmui-deconstructing-ajp.html) |
| 2026-10-30 | **Hardening Linux Kernel: Blue Team CVE-2024-36971 Defense Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-linux-kernel-blue-team-cve.html) |
| 2026-10-30 | **Linux Kernel CVE-2024-36971: Route Cache UAF Exploitation** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/linux-kernel-cve-2024-36971-route-cache.html) |
| 2026-10-29 | **Hardening Active Directory: Blue Team Kerberos Diamond Ticket Defense** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-active-directory-blue-team_01245094533.html) |
| 2026-10-29 | **Kerberos Diamond Ticket: Deconstructing TGT PAC Forgery Architecture** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/kerberos-diamond-ticket-deconstructing_0514232920.html) |
| 2026-10-28 | **Hardening GitLab CI/CD: Blue Team CVE-2024-6385 Pipeline Defense** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-gitlab-cicd-blue-team-cve.html) |
| 2026-10-28 | **GitLab: Threat Modeling CVE-2024-6385 CI/CD Pipeline Takeover** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/gitlab-threat-modeling-cve-2024-6385.html) |
| 2026-10-27 | **Hardening AWS EKS IRSA: Blue Team OIDC & Pod Identity Guide** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-aws-eks-irsa-blue-team-oidc.html) |
| 2026-10-27 | **AWS EKS IRSA: Deconstructing OIDC Federation & IAM Escalation** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/aws-eks-irsa-deconstructing-oidc.html) |
| 2026-10-26 | **Hardening Microsoft AutoGen: Blue Team Multi-Agent Sandbox Guide** | `AI Security & AI Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-microsoft-autogen-blue-team.html) |
| 2026-10-26 | **AutoGen: Threat Modeling Multi-Agent Sandbox Escapes** | `AI Security & AI Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/autogen-threat-modeling-multi-agent.html) |
| 2026-10-25 | **Hardening Windows LSASS: Blue Team PPL & Credential Guard Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-windows-lsass-blue-team-ppl.html) |
| 2026-10-25 | **Windows LSASS: Deconstructing PPL Bypasses and Memory Dump Forensics** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/windows-lsass-deconstructing-ppl.html) |
| 2026-10-24 | **Hardening ConnectWise ScreenConnect: Blue Team CVE-2024-1709 Defense** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-connectwise-screenconnect.html) |
| 2026-10-24 | **ScreenConnect: Threat Modeling CVE-2024-1709 Pre-Auth RCE** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/screenconnect-threat-modeling-cve-2024.html) |
| 2026-10-23 | **Hardening Linux Dynamic Linker: glibc CVE-2023-4911 Blue Team Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-linux-dynamic-linker-glibc.html) |
| 2026-10-23 | **glibc: Deconstructing CVE-2023-4911 Looney Tunables LPE** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/glibc-deconstructing-cve-2023-4911.html) |
| 2026-10-22 | **Hardening Active Directory: Blue Team Unconstrained Delegation Guide** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-active-directory-blue-team_01867136293.html) |
| 2026-10-22 | **Active Directory: Deconstructing Unconstrained Delegation Takeover** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/active-directory-deconstructing.html) |
| 2026-10-21 | **Hardening Git SCM: Blue Team Submodule Hook RCE Defense Guide** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-git-scm-blue-team-submodule.html) |
| 2026-10-21 | **Git SCM: Deconstructing CVE-2024-32002 Submodule Hook RCE** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/git-scm-deconstructing-cve-2024-32002.html) |
| 2026-10-20 | **Hardening Kubernetes Ingress: Blue Team Ingress-NGINX Defense Guide** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-kubernetes-ingress-blue-team.html) |
| 2026-10-20 | **Kubernetes Ingress-NGINX: Deconstructing Annotation Injection RCE** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/kubernetes-ingress-nginx-deconstructing.html) |
| 2026-10-19 | **Hardening LangGraph Agents: Blue Team Memory Poisoning Defense Guide** | `AI Security & AI Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-langgraph-agents-blue-team.html) |
| 2026-10-19 | **LangGraph: Deconstructing Agent Memory Poisoning RCE** | `AI Security & AI Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/langgraph-deconstructing-agent-memory.html) |
| 2026-10-18 | **Hardening Windows ETW: Blue Team Telemetry Blinding Defense Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-windows-etw-blue-team.html) |
| 2026-10-18 | **Windows ETW: Deconstructing EtwEventWrite Telemetry Blinding** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/windows-etw-deconstructing.html) |
| 2026-10-17 | **Hardening Cisco IOS XE: Blue Team Web UI Zero-Day Defense Guide** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-cisco-ios-xe-blue-team-web-ui.html) |
| 2026-10-17 | **Cisco IOS XE: Deconstructing Web UI Zero-Day and Lua Implant Chains** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/cisco-ios-xe-deconstructing-web-ui-zero.html) |
| 2026-10-16 | **Hardening Container Runtimes: Blue Team Leaky Vessels Defense Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-container-runtimes-blue-team.html) |
| 2026-10-16 | **runc CVE-2024-21626: Deconstructing Leaky Vessels Container Escape** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/runc-cve-2024-21626-deconstructing.html) |
| 2026-10-15 | **Hardening Active Directory: Blue Team DPAPI Defense Guide** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-active-directory-blue-team.html) |
| 2026-10-15 | **Active Directory DPAPI: Deconstructing Domain Backup Key Theft** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/active-directory-dpapi-deconstructing.html) |
| 2026-10-14 | **Hardening Sonatype Nexus 3: Blue Team Supply Chain Defense Guide** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-sonatype-nexus-3-blue-team.html) |
| 2026-10-14 | **Sonatype Nexus 3: Deconstructing CVE-2024-4956 Traversal to RCE** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/sonatype-nexus-3-deconstructing-cve.html) |
| 2026-10-13 | **Hardening AWS IAM: Blue Team PassRole Defense Guide** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-aws-iam-blue-team-passrole.html) |
| 2026-10-13 | **AWS IAM Privilege Escalation: Deconstructing PassRole Abuse** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/aws-iam-privilege-escalation.html) |
| 2026-10-12 | **Hardening CrewAI: Blue Team AI Agent Sandbox Guide** | `AI Security & AI Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-crewai-blue-team-ai-agent.html) |
| 2026-10-12 | **CrewAI CVE-2026-2275: Deconstructing Agent RCE Chains** | `AI Security & AI Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/crewai-cve-2026-2275-deconstructing.html) |
| 2026-10-11 | **Hardening Entra ID: Blue Team Token Protection Guide** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-entra-id-blue-team-token.html) |
| 2026-10-11 | **Entra ID Primary Refresh Token: Deconstructing Pass-the-PRT** | `DFIR & Architecture` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/entra-id-primary-refresh-token.html) |
| 2026-10-10 | **Hardening Check Point Gateways: Blue Team Defense Guide** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-check-point-gateways-blue.html) |
| 2026-10-10 | **Check Point Quantum Gateway: CVE-2024-24919 Traversal** | `Threat Research & OSINT` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/check-point-quantum-gateway-cve-2024.html) |
| 2026-10-09 | **Hardening Linux Against OverlayFS: Blue Team Defense Guide** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-linux-against-overlayfs-blue.html) |
| 2026-10-09 | **Linux OverlayFS: Deconstructing CVE-2023-0386 SUID Privilege Escalation** | `Systems & Platform Engineering` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/linux-overlayfs-deconstructing-cve-2023.html) |
| 2026-10-08 | **Hardening Active Directory Kerberos: PAC Validation & Diamond Ticket Defense** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-active-directory-kerberos-pac.html) |
| 2026-10-08 | **Kerberos Diamond Ticket: Deconstructing TGT Forgery Architecture** | `Offensive Security & Identity` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/kerberos-diamond-ticket-deconstructing.html) |
| 2026-10-07 | **Hardening GitLab CI/CD: Blue Team Pipeline Defense Guide** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-gitlab-cicd-blue-team.html) |
| 2026-10-07 | **GitLab: Deconstructing CI/CD Pipeline Impersonation** | `DevSecOps` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/gitlab-deconstructing-cicd-pipeline.html) |
| 2026-10-06 | **Hardening AWS EKS Pod Identity: Blue Team Defense Guide** | `Cloud & Infrastructure Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-aws-eks-pod-identity-blue.html) |
| 2026-10-06 | **AWS EKS Pod Identity: Deconstructing Workload Token Interception** | `Cloud Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/aws-eks-pod-identity-deconstructing.html) |
| 2026-10-06 | **Hardening LiteLLM AI Gateway: Blue Team Defense Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-litellm-ai-gateway-blue-team.html) |
| 2026-10-05 | **LiteLLM: Deconstructing AI Gateway MCP RCE Chain** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/litellm-deconstructing-ai-gateway-mcp.html) |
| 2026-10-05 | **Hardening AD FS: Blue Team Golden SAML Defense Guide** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-ad-fs-blue-team-golden-saml.html) |
| 2026-10-04 | **Golden SAML: Deconstructing ADFS Token Forgery Architecture** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/golden-saml-deconstructing-adfs-token.html) |
| 2026-10-04 | **Hardening Citrix NetScaler: Blue Team Defense Guide** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-citrix-netscaler-blue-team.html) |
| 2026-10-03 | **Hardening Linux Against Dirty Pipe: Blue Team Defense Guide** | `Kernel & Linux` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-linux-against-dirty-pipe-blue.html) |
| 2026-10-02 | **Linux Kernel Dirty Pipe: Deconstructing Page Cache Overwrite Mechanics** | `Kernel & Linux` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/linux-kernel-dirty-pipe-deconstructing.html) |
| 2026-10-02 | **Hardening AD CS Web Enrollment: Blue Team Defense Guide** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-ad-cs-web-enrollment-blue.html) |
| 2026-10-01 | **AD CS ESC8: Deconstructing NTLM Relay to Web Enrollment** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/ad-cs-esc8-deconstructing-ntlm-relay-to.html) |
| 2026-10-01 | **Hardening Jenkins Controllers: Blue Team Defense Guide** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/10/hardening-jenkins-controllers-blue-team.html) |
| 2026-09-30 | **Jenkins Core: Deconstructing the CLI File Read RCE Chain** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/jenkins-core-deconstructing-cli-file.html) |
| 2026-09-30 | **Hardening GCP Service Accounts: Blue Team Defense Guide** | `Cloud Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-gcp-service-accounts-blue.html) |
| 2026-09-29 | **GCP IAM: Service Account Impersonation Deep-Dive** | `Cloud Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/gcp-iam-service-account-impersonation.html) |
| 2026-09-29 | **Hardening Ray AI Clusters: Blue Team Defense Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-ray-ai-clusters-blue-team.html) |
| 2026-09-28 | **Ray AI Framework: Deconstructing ShadowRay Cluster RCE** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/ray-ai-framework-deconstructing.html) |
| 2026-09-28 | **Hardening Active Directory: Blue Team DCSync Defense Guide** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-active-directory-blue-team_0958470769.html) |
| 2026-09-27 | **Active Directory DCSync: Deconstructing MS-DRSR Architecture** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/active-directory-dcsync-deconstructing.html) |
| 2026-09-27 | **Hardening Ivanti Connect Secure: Blue Team Defense Guide** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-ivanti-connect-secure-blue.html) |
| 2026-09-26 | **Ivanti Connect Secure: Deconstructing the Edge Zero-Day Chain** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/ivanti-connect-secure-deconstructing.html) |
| 2026-09-26 | **Hardening Linux Kernel eBPF: Blue Team Defense Guide** | `Kernel & Linux` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-linux-kernel-ebpf-blue-team.html) |
| 2026-09-25 | **Linux Kernel eBPF: Deconstructing Verifier Logic Flaws** | `Kernel & Linux` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/linux-kernel-ebpf-deconstructing.html) |
| 2026-09-25 | **Hardening Active Directory: Blue Team RBCD Defense Guide** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-active-directory-blue-team.html) |
| 2026-09-24 | **Active Directory RBCD: Deconstructing Kerberos Delegation** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/active-directory-rbcd-deconstructing.html) |
| 2026-09-24 | **Hardening TeamCity: Blue Team Defense Guide** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-teamcity-blue-team-defense.html) |
| 2026-09-23 | **TeamCity: Deconstructing CI/CD Pipeline RCE** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/teamcity-deconstructing-cicd-pipeline.html) |
| 2026-09-23 | **Hardening Azure Managed Identity: Blue Team Defense Guide** | `Cloud Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-azure-managed-identity-blue.html) |
| 2026-09-22 | **Azure Managed Identity: Exploiting IMDS for Cloud Escalation** | `Cloud Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/azure-managed-identity-exploiting-imds.html) |
| 2026-09-22 | **Hardening Ollama: Blue Team Defense Guide** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-ollama-blue-team-defense-guide.html) |
| 2026-09-21 | **Ollama: Deconstructing the Probllama RCE** | `AI Security` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/ollama-deconstructing-probllama-rce.html) |
| 2026-09-21 | **Hardening Linux Binaries: Blue Team Defense Guide** | `Kernel & Linux` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-linux-binaries-blue-team.html) |
| 2026-09-20 | **XZ Utils: Deconstructing the IFUNC Backdoor** | `Kernel & Linux` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/xz-utils-deconstructing-ifunc-backdoor.html) |
| 2026-09-20 | **Hardening FortiManager: Blue Team Defense Guide** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-fortimanager-blue-team.html) |
| 2026-09-19 | **FortiManager FortiJump: Threat Modeling the FGFM Zero-Day** | `Infra & CI/CD` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/fortimanager-fortijump-threat-modeling.html) |
| 2026-09-19 | **Hardening Linux Kernel nf_tables: Blue Team Defense Guide** | `Kernel & Linux` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-linux-kernel-nftables-blue.html) |
| 2026-09-18 | **Linux Kernel CVE-2024-1086: Deconstructing the nf_tables UAF** | `Kernel & Linux` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/linux-kernel-cve-2024-1086.html) |
| 2026-09-18 | **Hardening Active Directory: Shadow Credentials Defense Guide** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/hardening-active-directory-shadow.html) |
| 2026-09-17 | **Active Directory Shadow Credentials: msDS-KeyCredentialLink Abuse** | `Active Directory` | [Read Full Analysis & Threat Model](https://blogs.redwan.work/2026/09/active-directory-shadow-credentials.html) |
<!-- RESEARCH-CATALOG-END -->

---

## 📁 Repository Structure

```text
cybersecurity-research/
├── detections/
│   ├── sigma/          # Sigma detection rules (YAML)
│   ├── falco/          # Falco eBPF runtime detection policies
│   └── audit-scripts/  # PowerShell, Bash & Python audit scripts
├── README.md           # Research catalog and direct publication links
```

---

## 👨‍💻 Author & Research Inquiries

- **Author**: **Md. Redwan Ahmed** (Founder & CEO, [Fast Cyber Defense](https://fastcyberdefense.com))
- **Research Publication**: [blogs.redwan.work](https://blogs.redwan.work)
- **Portfolio**: [redwan.work](https://redwan.work)
- **LinkedIn**: [linkedin.com/in/redwancse](https://www.linkedin.com/in/redwancse)
- **ORCID**: [0009-0001-9419-4760](https://orcid.org/0009-0001-9419-4760)
