# Interesting links

# Intro

These are interesting links of projects, issues, tools ..etc that I thought I'd save here instead of getting lost between bookmarks and favorites of different browsers (PS: I know there are some free extensions for managing bookmarks but I still like the GitOps way :wink:).

# Articles, videos, attacks ..

## Learning platforms

Here are my favourites:

- Hacker101 (from HackerOne): <https://www.hacker101.com/> (recommend mentorship mondays)
- HTB academy: <https://academy.hackthebox.com> (checkout the silver plan)

## Vulnerabilities

- Shodan (search engine for IoT devices): <https://www.shodan.io/>
- VirusTotal: <http://virustotal.com/gui/>
- ExploitDB (reproducing exploits): <https://www.exploit-db.com/>
- NVD (NIST vulnerability DB): <https://nvd.nist.gov/vuln>

## Network

- SMTP smuggling: <https://www.youtube.com/watch?v=V8KPV96g1To&t=1s>

- DNS:

  - TLDs: <https://data.iana.org/TLD/tlds-alpha-by-domain.txt>

## Crypto

- Digital signatures explained: <https://www.youtube.com/watch?v=MaOyDcVMnXU>
- Password storage cheat sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html>

## Cracking

- Wordlists:

  - SecLists: <https://github.com/danielmiessler/SecLists>
  - Auto_Wordlists: <https://github.com/carlospolop/Auto_Wordlists>

## Linux

- Linux malware samples: <https://github.com/MalwareSamples/Linux-Malware-Samples>
- Kernel CVEs: <https://www.linuxkernelcves.com/>

- Privilege escalation:

  - GTFOBins: <https://gtfobins.github.io/>
  - Leverage LD_PRELOAD: <https://rafalcieslak.wordpress.com/2013/04/02/dynamic-linker-tricks-using-ld_preload-to-cheat-inject-features-and-investigate-programs/>

- Reverse shells:

  - Payloads all the things - Reverse shells: <https://swisskyrepo.github.io/InternalAllTheThings/cheatsheets/shell-reverse-cheatsheet/>
  - PentestMonkey - Reverse shell cheatsheet: <https://web.archive.org/web/20200901140719/http://pentestmonkey.net/cheat-sheet/shells/reverse-shell-cheat-sheet>

- Container basics: <https://0xn3va.gitbook.io/cheat-sheets/container/overview/basics>

## Windows

- WSL:

  - Networking considerations: <https://learn.microsoft.com/en-us/windows/wsl/networking>

- Conditional access risks detections: <https://learn.microsoft.com/en-us/entra/id-protection/concept-identity-protection-risks>
- SMB relay attacks: <https://tcm-sec.com/smb-relay-attacks-and-how-to-prevent-them/>

## Programming

- Secure DLC: <https://learn.microsoft.com/en-us/azure/well-architected/security/secure-development-lifecycle>
- OWASP secure coding practices: <https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/>

## Web

- HTTP3 and QUIC: https://cabulous.medium.com/http-3-quic-and-how-it-works-c5ffdb6735b4

- Security headers:

  - OWASP Secure Headers Project: <https://owasp.org/www-project-secure-headers/>
  - HSTS (`Strict-Transport-Security`): <https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security>

- XSS:

  - Payload list: <https://github.com/payloadbox/xss-payload-list>
  - Tiny payloads: <https://github.com/terjanq/Tiny-XSS-Payloads>
  - Evasion cheat sheet: <https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html>
  - PortSwigger cheat sheet: <https://portswigger.net/web-security/cross-site-scripting/cheat-sheet>
  - Polygot list: <https://gist.github.com/ThanHuuTuan/9ae03167c3e397112f911679f1ee1545>

- Cache poisoning:

  - <https://portswigger.net/research/responsible-denial-of-service-with-web-cache-poisoning>
  - <https://portswigger.net/research/practical-web-cache-poisoning>

- OAuth account takeover: <https://blog.ostorlab.co/one-scheme-to-rule-them-all.html>
- GraphQL injection: <https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/GraphQL%20Injection>

# Tools

## Network

- The-Login: <https://github.com/The-Login>
- DNS:

  - dnsReaper: <https://github.com/punk-security/dnsReaper>
  - Recon: `dnsrecon`
  - Sublist3r: <https://github.com/aboul3la/Sublist3r>

## Crypto

- CyberChef: <https://gchq.github.io/CyberChef/>
- Quipqiup: <https://www.quipqiup.com/>

## Linux

- Privilege escalation:

  - LinPeas: <https://github.com/carlospolop/privilege-escalation-awesome-scripts-suite/tree/master/linPEAS>
  - LinEnum: <https://github.com/rebootuser/LinEnum>
  - LES (Linux Exploit Suggester): <https://github.com/mzet-/linux-exploit-suggester>
  - Linux Smart Enumeration: <https://github.com/diego-treitos/linux-smart-enumeration>
  - Linux Priv Checker: <https://github.com/linted/linuxprivchecker>

- Enumeration:

  - Enum4linux: <https://www.kali.org/tools/enum4linux/>

## Windows

- Evil-WinRM: <https://github.com/Hackplayers/evil-winrm>

## Programming

- Tfsec: <https://github.com/aquasecurity/tfsec/tree/master>

## Web

- Content discovery: `ffuf`, `dirb`, `gobuster` ..
- Requestbin (capture HTTP or whenbook requests when performing blind SSRF): <https://pipedream.com/requestbin>
- XSS Hunter Express: <https://github.com/mandatoryprogrammer/xsshunter-express>

## Social engineer

- Evilginx2: <https://github.com/kgretzky/evilginx2>
- Atomics: <https://github.com/redcanaryco/atomic-red-team>

## Flipper Zero

- BadUSB: <https://github.com/I-Am-Jakoby/Flipper-Zero-BadUSB>

# Techniques

## Web

- How to perform a directory scan ? Here are some examples:

```sh
# Use gobuster
gobuster dir -u http://bricks.thm -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -t 50 -r -s '200,204,301,403,401' -e 472 -b ''
```

# Podcasts

- Risky Business: <https://risky.biz/netcasts/risky-business/>
- IppSec: <https://www.youtube.com/@ippsec/videos>

# CTF

- 350+ THM rooms: <https://github.com/uttambodara/TryHackMeRoadmap#web>
