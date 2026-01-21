# Eclypse-bunnyscanner
Eclypse-bunnyscanner web scanner reporting device.

![vampiricbunny scanner](<pics/overall look.jpg>)



# Bug Hunting: The High-Stakes Digital Treasure Hunt Powered by Automation

Imagine slipping through the shadows of the internet like a modern-day treasure hunter, armed not with a map and shovel, but with lines of code, clever scripts, and an insatiable curiosity. This is bug hunting in 2026 – the thrilling, high-stakes world where ethical hackers race against time (and black-hat criminals) to uncover hidden security flaws before they become million-dollar exploits or front-page data breaches.

Every day, companies from Silicon Valley unicorns to global banks quietly open their digital doors through bug bounty programs, whispering: “Find our secrets. Tell us first. We’ll pay you handsomely.” Rewards can climb into six or even seven figures for the rare, devastating zero-day. But the real adrenaline rush? That moment when your tool chain lights up with a green “vulnerable” flag – proof you just discovered something dangerous that no one else had noticed yet.

Gone are the days when bug hunting meant spending weeks manually clicking through every page of a sprawling web app. Today’s hunters deploy automated pipelines that act like tireless digital bloodhounds, sniffing out weaknesses at machine speed across thousands of endpoints, subdomains, and cloud buckets. These pipelines are choreographed masterpieces of reconnaissance, probing, fuzzing, and analysis – and they’re becoming the secret weapon that separates consistent earners from occasional lucky finds.

The adventure begins quietly, almost stealthily, in Stage 0: Passive OSINT. Tools like TheHarvester slurp up email addresses tied to the target domain, Recon-ng stitches together fragments from public APIs, crt.sh spills subdomains hidden in certificate transparency logs, and WHOIS whispers registration secrets. No packets touch the target yet – you’re just eavesdropping on the open internet, building your mental map of the castle before you even approach the walls.

Then the pace quickens. Stage 1 unleashes subdomain discovery: Amass, Subfinder, Sublist3r, and dnscan race each other to unearth forgotten dev servers, staging environments, forgotten APIs – entire forgotten wings of the digital fortress. Suddenly your scope explodes from one domain to hundreds. Stage 2 confirms which ones are actually alive with lightning-fast HTTPX probes, while Stage 3’s Nmap and Masscan throw open the port gates, revealing web servers, databases, admin panels left carelessly exposed.

The deeper you dive, the more electric it gets. Stage 5’s testssl.sh rips apart TLS configurations, spotlighting weak ciphers or expired certs that could let an attacker impersonate the entire site. Stage 6’s Nuclei scanner blitzes through known CVEs like a heat-seeking missile, while Nikto and WhatWeb fingerprint ancient software versions begging to be exploited.

Crawling turns predatory in Stage 7: GoSpider and Hakrawler slither through pages, unearthing hidden admin logins and API docs never meant for public eyes. Stage 8 brings the brute-force thunder – FFUF and Gobuster hammer directories at blistering speed, cracking open /backup/, /.git/, /config.php – places where developers accidentally left the keys under the mat.

The real fireworks ignite in the injection and logic stages. WFuzz and SQLMap dance through parameters, hunting for that one unescaped input that could dump an entire database. TruffleHog and GitLeaks sniff out API keys accidentally committed to public repos. Dalfox and XSStrike craft surgical XSS payloads that could hijack admin sessions. HTTP Smuggler toys with request smuggling tricks that turn innocent-looking endpoints into backdoors. Every green hit feels like cracking a safe.

By Stage 13 you’re testing authentication mazes – JWT signature bypasses, privilege escalation paths, broken object references – the subtle logic flaws that separate “user” from “admin.” Stage 14 compiles the evidence into beautiful, damning reports complete with screenshots and attack path visualizations. And in Stage 15, the final act, simulated exploitation chains show exactly how a criminal could combine these flaws into a full compromise – all without ever crossing the ethical line.

This automated symphony doesn’t replace the human hunter; it amplifies them. It lets one person cover the ground that once required a team. It turns weeks of tedious work into hours of focused hunting. And when that rare, high-severity finding lands – when you chain a subdomain takeover to an IDOR to a secrets leak and suddenly you’re looking at critical remote code execution – the rush is indescribable.

Bug hunting today is no longer just a technical skill. It’s a vivid, pulse-quickening pursuit: part detective story, part high-tech treasure hunt, part digital gladiatorial combat. With powerful automated pipelines at your command, you’re not just finding bugs – you’re rewriting the rules of the game, one beautifully exploited vulnerability at a time.



## What it does and how a closer look:

 Wild cards are ok and it will also do ip addresses put the targets on 1 side not to touch on the other.

![Targets](pics/1.JPG)

In security assessments such as bug hunting and penetration testing, different clients have different comfort levels with how much interaction they allow with their systems. Some organizations permit active scanning, which involves sending traffic, probing endpoints, and using automated tools to identify vulnerabilities. Active methods can reveal deeper issues because they simulate real attacker behavior, but they also carry more risk — such as triggering alerts, impacting performance, or interacting with sensitive systems. Clients who understand and accept these risks often allow active scanning under controlled conditions and with explicit authorization.

Other clients restrict testing to passive techniques only, meaning testers can observe, analyze, and review systems without generating intrusive traffic. Passive approaches might include reviewing public information, analyzing configurations, or monitoring network data without directly probing services. These clients typically choose passive-only testing to avoid operational disruption, reduce legal exposure, or protect critical infrastructure. While passive testing is safer, it provides a narrower view of potential vulnerabilities, so the scope and expectations must be clearly defined from the start.
* this is the master on off it will auto select off or on whatever is active or passive by this box

![rules](pics/2.JPG)

Stage 0: Passive OSINT
Tools: TheHarvester (email harvesting), Recon-ng (OSINT framework requiring API keys), crt.sh (SSL certificates), WHOIS (domain registration info), dig (DNS lookup utility), DNS Enumeration (A, MX, NS, TXT, SOA records).
Example: Collects publicly available information such as email addresses, domain records, and certificates to build a profile of the target without direct interaction.


Stage 1: Subdomain Discovery
Tools: Amass (passive enumeration), Subfinder (fast passive enumeration), Assetfinder (related domains), Sublist3r (search engines), dnscan (fast DNS toolkit).
Example: Identifies subdomains associated with the target domain through passive sources like search engines and DNS queries to map the attack surface.


Stage 2: Live Host Detection
Tools: HTTPX (probing for live web servers), HTTPProbe (backup verification).
Example: Verifies which hosts from DNS-resolved targets are actively responding over HTTP/HTTPS to confirm reachable web servers.


Stage 3: Port & Service Scan
Tools: Nmap (port scanning and service detection), Masscan (fast port scanner).
Example: Scans open ports on target hosts and identifies running services, such as web servers or databases, to detect potential entry points.


Stage 4 is the top api icons for more public data: aka shodan free or paid.
Has the abilty to use api as well as masking if you wish to stream while hacking 

![alt text](pics/17.png)

Stage 5: TLS/SSL Analysis
Tools: testssl.sh (comprehensive SSL/TLS testing), Sslyze (fast SSL/TLS scanner).
Example: Analyzes SSL/TLS configurations for weaknesses like outdated protocols, weak ciphers, or misconfigurations that could lead to man-in-the-middle attacks.


Stage 6: Web Vulnerability Scan
Tools: Nuclei (fast vulnerability scanner with templates), WhatWeb (web technology fingerprinting), Fingerprinting (active), Nikto (comprehensive web server scanner).
Example: Detects common web vulnerabilities such as misconfigurations, outdated software, or known exploits in server headers and responses.


Stage 7: URL & Endpoint Discovery
Tools: GoSpider (fast web spider), Hakrawler (web crawler), GAU (get all URLs from passive sources), JSFinder (JavaScript endpoint finder).
Example: Crawls and discovers hidden URLs, endpoints, or JavaScript files on the target to uncover unlinked resources or API paths.


Stage 8: Directory Brute Force
Tools: FFUF (fast web fuzzer), Gobuster (directory/file brute-forcer), Dirsearch (web path scanner), Feroxbuster (recursive content discovery).
Example: Brute-forces directories and files on the web server to find hidden or unprotected paths that may expose sensitive information.
Stage 9: Parameter Fuzzing
Tools: WFuzz (web application fuzzer), SQLMap (SQL injection detection and exploitation).
Example: Tests URL parameters for injection vulnerabilities like SQL injection by fuzzing inputs to identify exploitable flaws in data handling.

![stage 0](pics/2a.png)

Stage 10: Secrets & Cloud Exposure
Tools: TruffleHog (secrets scanner), GitLeaks (git secrets), Cloud_enum (cloud bucket enumeration), Nuclei (exposures/secrets templates), S3Scanner (AWS S3 bucket scanner), Bucket scanner (active).
Example: Scans for exposed secrets like API keys or credentials in public repositories, cloud storage, or code leaks that could allow unauthorized access.


Stage 11: API & JavaScript Intelligence
Tools: Kiterunner (API endpoint discovery), Arjun (parameter discovery), LinkFinder (endpoint extraction from JS), JSLeak (JavaScript secrets scan), Retire.js (vulnerable JS library detection), Semgrep (JavaScript SAST).
Example: Analyzes APIs and JavaScript files for endpoints, parameters, or vulnerable libraries that might enable attacks like API abuse or client-side exploits.


Stage 12: Logic, Injection Abuse
Tools: Dalfox (XSS scanner), XSStrike (intelligent XSS), CRLFuzz (CRLF injection), NoSQLMap (NoSQL injection), HTTP Smuggler (CLTE/TECL), Corsy (CORS misconfiguration).
Example: Probes for logic flaws and injection attacks such as XSS or CORS misconfigurations that could bypass security controls or execute unauthorized actions.


Stage 13: Auth Tooling
Tools: AutoForze (privilege escalation), AuthMatrix (endpoint/role matrix), JWT Tooling (token analysis), Custom IDOR Enumerator.
Example: Tests authentication mechanisms for vulnerabilities like broken access controls, JWT misconfigurations, or insecure direct object references.


Stage 14: Reporting
Tools: Gowitness (screenshots), Aquatone (visual diff), Evidence Correlator, Auto-Report Generator.
Example: Compiles findings into structured reports with screenshots and correlated evidence to document vulnerabilities and suggest remediations.


Stage 15: Exploitation
Tools: Attack Path Generator, Business Object Mapper, Logic Gap Detector, Rate Limit & Abuse Advisor, Race Condition Assistant, Manual Payload Workspace, Analyst Notes Engine.
Example: Simulates advanced exploitation paths, such as chaining vulnerabilities or testing rate limits, to assess potential impacts in a controlled manner.

![10 to 15](pics/4-1.JPG)

It can estimate the amount of time required based on which options are selected or deselected, and it also includes convenient “Select All” and “Select None” controls. When the process is finished or even if it’s stopped early, you can click View Results to generate a report. It also provides the option to export a JSON file containing the data collected up to that point.

Risk score located in this picture is powered by bug crowed  and will go up depending what is found per url (so if google has some but not enough bugs it might say 30/100 p5)

The download section will let you download any part already done in the scan part via text file.
POC will only be ran once all other steps are done. This attempts to prove to the satisfaction of bug crowed the bug is real and why.

![live output](pics/6.JPG)
This is the live out put (whats its doing right now) 
![output](pics/23.png)


Has over all status bar + a status bar for each section:
![status bar](pics/22.png)
![alt text](pics/16.png)

If you push the results button it will give a full report based off the url you are currently selected:

![site](pics/15.png)

![overall](pics/24.png)

Charts based off scans:

![alt text](pics/19-1.png)

![alt text](pics/25-1.png)

Additonal report per section:


![alt text](pics/18-1.png)
![alt text](pics/26-1.png)

The following is a example of options for just ONE of the scans it has 70 overall tools and over 650 options not counting total customization of things like passwords or attacks.
You will also see scan suggestions if the person is not familar with or forgot what may or may not be ok.

![alt text](pics/14.JPG)

![alt text](pics/7-4.JPG)

![alt text](pics/8.-2.JPG)

![alt text](pics/9-2.JPG)

![alt text](pics/10.JPG)

![alt text](pics/11.JPG)

![alt text](pics/12.JPG)

![alt text](pics/13.JPG)