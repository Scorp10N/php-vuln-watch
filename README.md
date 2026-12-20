# php-vuln-watch

Curated list of PHP core (`php-src`) security advisories published from 1 October to 18 December 2026: severity, who is exposed, and fixed versions.

**Last checked: 18 December 2026.** This is a snapshot, not a live feed. It is unofficial and not affiliated with the PHP project. Always confirm against the linked advisory.

## Upgrade to

| Branch | Version with all fixes listed here | Security support ends |
|---|---|---|
| 8.2 | 8.2.37 | **31 December 2026** |
| 8.3 | 8.3.38 | 31 December 2027 |
| 8.4 | 8.4.29 | 31 December 2028 |
| 8.5 | 8.5.14 | 31 December 2029 |
| 8.6 | 8.6.1 | 31 December 2030 |

Distribution packages often backport fixes without changing the upstream version number. Check your vendor's changelog for the CVE ID. Restart PHP-FPM or Apache after upgrading.

## Actively exploited

Both are in CISA's [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) (catalog version 2026.12.17): added 26 October 2026, remediation due 29 October 2026. They are known as "PHP2Shell".

| CVE | CVSS v4 | Issue | Exposure | Fixed in |
|---|---|---|---|---|
| [CVE-2026-109618](https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w) | 9.2 | RCE through out-of-memory corruption | Demonstrated on `mod_php` with prefork workers. FPM considered susceptible, no FPM exploit shown | 8.2.35, 8.3.36, 8.4.27, 8.5.12 |
| [CVE-2026-109619](https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp) | 9.2 | RCE through stale global state | A fatal error leaves state that a later request on the same worker uses. Confirmed with `fatal_error_backtraces` (8.5, `mod_php`) and session upload progress (`mod_php`, FPM) | 8.2.35, 8.3.36, 8.4.27, 8.5.12 |

Patching does not remove an attacker who is already in. Check exposed servers for compromise.

CVSS scores are the v4 scores from each advisory.

## 17 December 2026

Fixed in 8.2.37, 8.3.38, 8.4.29, 8.5.14, 8.6.1.

| CVE | Severity | CVSS | Component | Issue | Exposed when |
|---|---|---|---|---|---|
| [CVE-2026-151070](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph) | Critical | 9.3 | MySQL | Escaping bypass, SQL injection | Connection charset is `gb18030`. Server-side prepares are safe. **PDO_MySQL built against libmysqlclient is not fixed by the PHP patch** |
| [CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q) | Critical | 9.2 | Apache SAPI | Use-after-free on internal redirect | `mod_php` |
| [CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r) | Critical | 9.2 | Apache SAPI | Memory corruption after aborted include | `mod_php` with `virtual()` or SSI |
| [CVE-2026-128988](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp) | Critical | 9.2 | Shell escaping | Command injection | `mail()` fifth argument or `escapeshellcmd()` under a multibyte locale or code page |
| [CVE-2026-150691](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m) | Critical | 9.2 | OPcache | JIT memory corruption | JIT enabled (not default); not directly attacker-triggered |
| [CVE-2026-150185](https://github.com/php/php-src/security/advisories/GHSA-m3cg-vcm6-v2vc) | High | 8.7 | Shell escaping | Requests hang | ZTS builds with multibyte `setlocale()` |
| [CVE-2024-8928](https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p) | High | 8.7 | Engine | Leftover temp files fill the disk | CGI, FPM or LiteSpeed with file uploads |
| [CVE-2026-150739](https://github.com/php/php-src/security/advisories/GHSA-2cjx-4p9f-p5vq) | High | 8.2 | Date | Unbounded loop, denial of service | Request-controlled timestamp passed to `getTransitions()` |
| [CVE-2026-151056](https://github.com/php/php-src/security/advisories/GHSA-2j6r-mvv5-p6pf) | Moderate | 6.9 | SOAP | Crash through recursive WSDL groups | Attacker-controlled WSDL |
| [CVE-2026-151055](https://github.com/php/php-src/security/advisories/GHSA-m3cq-rxj5-32q9) | Moderate | 6.9 | SOAP | Crash through self-referencing attribute | Attacker-controlled WSDL |
| [CVE-2026-151083](https://github.com/php/php-src/security/advisories/GHSA-588p-2r25-9crr) | Moderate | 6.9 | mysqlnd | Over-read in server packets | Malicious or compromised MySQL server |
| [CVE-2026-151112](https://github.com/php/php-src/security/advisories/GHSA-jh9v-8282-q3w8) | Moderate | 6.9 | PDO Firebird | Uninitialized memory returned | Malicious Firebird server |
| [CVE-2026-150690](https://github.com/php/php-src/security/advisories/GHSA-846w-7xwm-8x7c) | Moderate | 6.3 | OPcache | Type confusion crashes workers | OPcache enabled |
| [CVE-2026-150728](https://github.com/php/php-src/security/advisories/GHSA-8mvj-9vcm-2r68) | Moderate | 6.3 | Session | Leaks whether a path exists | `files` handler with `session.use_strict_mode=1` |
| [CVE-2026-150387](https://github.com/php/php-src/security/advisories/GHSA-q8fm-p8fx-h6r6) | Moderate | 5.3 | FPM | XSS in sample status page | Bundled `status.html` is served. **Upgrading does not replace copies in your document root** |

## 19 November 2026

Fixed in 8.2.36, 8.3.37, 8.4.28, 8.5.13.

| CVE | Severity | CVSS | Component | Issue | Exposed when |
|---|---|---|---|---|---|
| [CVE-2026-129289](https://github.com/php/php-src/security/advisories/GHSA-qc49-hpvq-g2w6) | Critical | 9.2 | FPM | Request smuggling | Persistent backend connections and `php://input` not fully read |
| [CVE-2026-126714](https://github.com/php/php-src/security/advisories/GHSA-fm2m-fjf5-v3cp) | Critical | 9.2 | Session | RCE from partly overwritten session files | `files` handler, influenced session data, interrupted write, gadget chain |
| [CVE-2026-115560](https://github.com/php/php-src/security/advisories/GHSA-658j-r8rw-q6mx) | Critical | 9.2 | Session | RCE from serializer mismatch | Upload progress on, mixed serializers on one store, gadget chain |
| [CVE-2026-129496](https://github.com/php/php-src/security/advisories/GHSA-gr4f-wgx5-jpfv) | Critical | 9.2 | Date | Timezone cache use-after-free, RCE | Non-ZTS, file `error_log`, startup diagnostic |
| [CVE-2026-129481](https://github.com/php/php-src/security/advisories/GHSA-g3vh-838c-65v7) | Critical | 9.2 | Session | Use-after-free after interrupted shutdown | 8.3 and later, user stream wrapper raising a fatal error |
| [CVE-2026-129182](https://github.com/php/php-src/security/advisories/GHSA-2fjv-p558-g82m) | Critical | 9.2 | Engine | Use-after-free in last error backtrace | 8.5 only, specific ini settings |
| [CVE-2026-129474](https://github.com/php/php-src/security/advisories/GHSA-8mjj-2r7p-4hg2) | Critical | 9.2 | Engine | Use-after-free in magic method backtraces, RCE | 8.5 only, `zend.exception_ignore_args=0` |
| [CVE-2026-129291](https://github.com/php/php-src/security/advisories/GHSA-jm4m-qfqx-967m) | High | 8.8 | FPM | Local privilege escalation | Code execution in a worker, `catch_workers_output` on (official Docker images enable it), epoll, root master. No 8.1 fix |
| [CVE-2026-127960](https://github.com/php/php-src/security/advisories/GHSA-mmf9-xm3v-hg2x) | High | 8.7 | HTTP wrapper | Denial of service via folded headers | PHP fetches an attacker-controlled HTTP response. No 8.1 fix |
| [CVE-2026-128064](https://github.com/php/php-src/security/advisories/GHSA-f6gg-rchx-xw8j) | High | 8.2 | Stream wrappers | Mixed-case `HTTPS://` or `FTPS://` sent in plaintext | Uppercase scheme, direct or via redirect |
| [CVE-2026-128090](https://github.com/php/php-src/security/advisories/GHSA-68fq-fh7h-f8gr) | High | 7.7 | PHAR | OpenSSL signature bypass | Attacker can modify a signed phar |
| [CVE-2026-129538](https://github.com/php/php-src/security/advisories/GHSA-5j3f-64r7-f564) | Moderate | 6.9 | CGI | Out-of-bounds read and write | `php-cgi` with `cgi.fix_pathinfo=1` and a specific server mapping |
| [CVE-2026-129438](https://github.com/php/php-src/security/advisories/GHSA-mg3p-mxj9-g2mm) | Moderate | 6.3 | URI | Wrong RFC 3986 serialization | 8.5 only, URI of about 2 GiB |
| [CVE-2026-129506](https://github.com/php/php-src/security/advisories/GHSA-4646-p932-gw34) | Moderate | 6.3 | SOAP | Use-after-free on DTD entities | SOAP server processing untrusted XML |
| [CVE-2026-129501](https://github.com/php/php-src/security/advisories/GHSA-x8r7-mg3g-74hg) | Moderate | 6.3 | DOM | Double free on XML serialization | 8.4 and later, `Dom\*Document::saveXml()` on untrusted input |
| [CVE-2026-15353](https://github.com/php/php-src/security/advisories/GHSA-q23r-hr55-xmpg) | Moderate | 6.3 | SOAP | Information disclosure | Crafted arrays, decoded result exposed |
| [CVE-2026-129292](https://github.com/php/php-src/security/advisories/GHSA-3mg3-cr28-46gc) | Moderate | 5.3 | FPM | XSS in status endpoint | Operator views `full&html` status output |

## Scope and method

- **Included:** all 34 advisories found in the [php-src advisory list](https://github.com/php/php-src/security/advisories) dated 1 October to 18 December 2026 (14 critical, 7 high, 13 moderate).
- **Not included:** Composer, frameworks (Laravel, Symfony), CMSs and plugins (WordPress), and third-party extensions.
- **No exploit code** is collected here.
- "Exposed when" is a short paraphrase. It leaves out detail, so do not treat it as proof that you are unaffected.
- Only the two PHP2Shell CVEs showed up in the CISA catalog check for PHP entries added since 1 October.

## Corrections

Open an issue with the CVE ID and a link to a primary source.

## License

[CC BY 4.0](LICENSE). Credit "php-vuln-watch" and link to this repository. The linked advisories and other third-party material keep their own terms.
