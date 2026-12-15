# Toolchain

**NullCadre is 478 offensive capabilities of its own code**, driven by a catalogue of 166
action specifications. 338 of them reach a live target and sit behind the
authorisation gate; the other 140 decide what they decide from material already collected, and
contact nothing. That is the platform.

Beneath those sit the **95 third-party tools** listed on this page. They were read, evaluated and wrapped behind
a single interface so that each exposes version, health, capabilities, structured output, errors,
timeouts, cancellation and evidence uniformly. They are the commodity layer: anyone can install them.

**Every one is free to install and publishes its source, and no commercial scanner is required to run
the platform.** Most are open source under a standard licence; WPScan is published under its own
public-source licence, which permits its use in a penetration tester's toolkit. One commercial scanner
can be connected: an optional, detection-only connector to Burp Suite, for an operator who holds its
licence. It is not in the list below, because the platform does not run it.

Studying their output formats and failure modes was itself a research task: a tool that fails silently
reports nothing, and nothing reads exactly like a clean result.

---

*How the list is counted. Each tool here is one the platform's own code asks for before it runs it:
every availability check in the tree was executed with a lookup that records each name it is asked
for, and the few tools driven without such a check were found by reading the modules that run them.
Aliases of one tool, and programs from one suite, count once. Libraries used inside the platform's own
process, and operating-system utilities such as a DNS resolver, version control or a sandbox, are not
counted. The figure on the index page is the sum of the Tools column below.*

*The list this replaces held 79 and had drifted both ways: it still named hydra, whose wrapper was
deleted at 2.746.1018, and it missed 17 tools the platform had begun to drive. It had been kept by
hand, which is the failure this library warns about, so it is now counted instead.*

<div align="center">

| Area | | Tools |
|---|---|--:|
| Crawl and URL collection | `█████████████████████████` | **10** |
| Host and port discovery | `██████████████████████` | **9** |
| Subdomain and DNS | `██████████████████████` | **9** |
| Web and API scanning | `██████████████████████` | **9** |
| Source analysis and secrets | `█████████████████` | **7** |
| Mobile and binary analysis | `█████████████████` | **7** |
| Content and parameter discovery | `███████████████` | **6** |
| TLS and protocol posture | `███████████████` | **6** |
| Platform-specific | `███████████████` | **6** |
| Injection and out-of-band confirmation | `████████████` | **5** |
| Windows and directory services | `████████████` | **5** |
| Network ranges and programme scope | `██████████` | **4** |
| Wireless | `██████████` | **4** |
| Credentials and tokens | `███████` | **3** |
| Cloud and infrastructure posture | `███████` | **3** |
| Vulnerability intelligence | `█████` | **2** |

</div>

The platform's own modules outnumber these by more than six to one, and **338 of its 632 sit behind the
authorisation gate** because they can reach a live target. A further 140 are offline analysis:
they read collected source and artefacts and contact nothing, which is why a gate-based count
alone understates the arsenal. The remainder parse, correlate, score and report.

| Area | Tools |
|---|---|
| Host and port discovery | nmap · masscan · naabu · fping · arp-scan · nbtscan · traceroute · fingerprintx · httpx |
| Subdomain and DNS | amass · subfinder · puredns · massdns · dnsgen · dnsrecon · subzy · bbot · theHarvester |
| Network ranges and programme scope | asnmap · mapcidr · uncover · bbscope |
| Crawl and URL collection | katana · gau · waymore · uro · gf · qsreplace · unfurl · hakoriginfinder · cdncheck · gowitness |
| Content and parameter discovery | ffuf · feroxbuster · gobuster · arjun · kiterunner · x8 |
| Web and API scanning | nuclei · nikto · whatweb · wafw00f · OWASP ZAP · domdig · grpcurl · proxify · mitmdump |
| Injection and out-of-band confirmation | sqlmap · commix · dalfox · ssrfmap · interactsh-client |
| TLS and protocol posture | sslscan · ssh-audit · tlsx · snmpwalk · onesixtyone · ldapsearch |
| Credentials and tokens | patator · kerbrute · jwt_tool |
| Platform-specific | wpscan · joomscan · droopescan · aem-hacker · s3scanner · cloudbrute |
| Windows and directory services | smbmap · enum4linux-ng · netexec · Responder · Metasploit Framework |
| Source analysis and secrets | semgrep · gitleaks · trufflehog · noseyparker · git-dumper · gitjacker · jsluice |
| Mobile and binary analysis | apktool · apkid · jadx · frida · objection · capa · floss |
| Wireless | aircrack-ng · wash · hcxdumptool · wifite |
| Cloud and infrastructure posture | trivy · prowler · checkov |
| Vulnerability intelligence | cvemap · searchsploit |

Vulnerability-intelligence feeds were integrated on the same terms. They include the national vulnerability
database, the known-exploited-vulnerabilities catalogue, exploit-prediction scoring and public exploit
archives, so that a version match is checked against an actual advisory instead of asserted from a
banner.

---

## What is not described here

These tools are the commodity layer: anyone can install them, and listing them gives nothing away. The
contribution sits above them: enforced scope validation, deterministic validation of every finding, a
confirmation-grade ceiling, and honest coverage reporting. **Which tool feeds which, in what order,
under what conditions, and how output becomes a verdict is not described.**
