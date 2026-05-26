## 🍪 COOKIES
1. Small data stored in browser, sent with every request automatically
2. Set by server via `Set-Cookie` response header
3. **Secure** = only sent over HTTPS, not HTTP
4. **HttpOnly** = JavaScript cannot read it via document.cookie
5. **SameSite=Lax** = not sent on cross-site POST requests (CSRF protection)
6. **SameSite=Strict** = not sent on ANY cross-site request including navigation
7. **SameSite=None** = sent on all cross-site requests (no protection)
8. **Domain=** = sent to that domain AND all its subdomains
9. **`__Host-`** = must have Secure + Path=/ + NO Domain attribute
10. **Max-Age=0** = deletes the cookie, session cookie = deleted when browser closes

---

## 🔒 HSTS
1. Forces browser to always use HTTPS for that domain
2. Header: `Strict-Transport-Security: max-age=31536000`
3. Simple HTTP→HTTPS redirect is NOT enough
4. Network attacker can strip the redirect (TLS/SSL stripping attack)
5. Cookie without Secure would already be sent before redirect
6. **preload** = browser enforces HTTPS even on very first visit
7. Submit domain to hstspreload.org for preload list
8. includeSubDomains = applies to all subdomains too
9. Only works after first HTTPS visit unless preloaded
10. HSTS is a browser-side enforcement mechanism

---

## 🌐 SAME-SITE POLICY
1. Based on registrable domain (eTLD+1)
2. a.example.com and b.example.com = same site
3. Less strict than Same-Origin Policy
4. Used for cookie scoping and site isolation
5. Public Suffix List determines the boundary
6. example.com and example.co.uk are different sites
7. Used for process boundary in site isolation
8. Isolation by scheme (http:// vs https://) also considered
9. JavaScript is isolated by Same-Origin Policy not Same-Site
10. Attribution and reputation also based on Same-Site

---

## 🛡️ SOP
1. **Origin = scheme + host + port** (ALL must match)
2. Scripts cannot READ cross-origin resources
3. Cross-origin embedding allowed (`<img>`, `<iframe>`, `<script>`)
4. Cross-origin reads are forbidden by default
5. Same-origin frames have full DOM access to each other
6. Cross-origin frames can still navigate each other (location.replace)
7. Stricter than Same-Site Policy
8. postMessage API allows controlled cross-origin communication
9. document.domain relaxation is deprecated
10. CORS is the mechanism to relax SOP for specific origins

---

## 🔗 FETCH API
1. JavaScript API to make HTTP requests from browser
2. Same-origin: full access, can read response
3. Cross-origin without CORS: request sent but response blocked
4. Simple request = GET/POST/HEAD + limited headers only
5. credentials: "include" sends cookies cross-origin
6. Non-simple requests trigger a preflight OPTIONS request
7. mode: "no-cors" sends request but response is opaque
8. Can set custom headers, method, body
9. Cannot set forbidden headers like Cookie, User-Agent directly
10. Fetch API replaces older XMLHttpRequest (XHR)

---

## 🌍 CORS
1. Server grants cross-origin JS access via response headers
2. `Access-Control-Allow-Origin: https://site.com`
3. `Access-Control-Allow-Credentials: true` needed for cookies
4. `Access-Control-Allow-Origin: *` cannot be used with credentials
5. **Preflight** = OPTIONS request sent before non-simple requests
6. Simple request = GET/POST/HEAD + limited Content-Type values
7. Vary: Origin must be set when origin is dynamically reflected
8. Access-Control-Max-Age caches preflight response
9. Access-Control-Allow-Methods lists permitted methods
10. Misconfigured CORS can leak authenticated data to attackers

---

## 💧 XS-LEAKS
1. Browser side-channel attacks inferring info across origins
2. **Timing**: slow response = logged in user (more data to generate)
3. **Image onerror/onload**: detects HTTP 200 vs 404 status
4. **Image dimensions**: leak variable-size content
5. **iframe blur event**: detects focusable elements with id
6. **Frame counting**: w.length leaks number of frames in page
7. **Max redirect**: browser limit leaks server-side redirects
8. Prevention: COOP header prevents window handle access
9. Prevention: SameSite cookies prevent credentialed requests
10. Prevention: frame-ancestors prevents iframe embedding

---

## 📋 CSP
1. HTTP header controlling what resources browser can load
2. `script-src 'self'` = only same-origin scripts, NO inline scripts
3. **Nonce**: unique random value per response added to script tags
4. Nonce must be unique per response (attacker cannot predict it)
5. `frame-ancestors 'none'` = prevents clickjacking
6. `base-uri 'none'` = prevents base tag hijacking of nonce scripts
7. `default-src` = fallback for all resource types without own directive
8. `connect-src` = controls fetch/XHR/WebSocket destinations
9. `form-action` = controls where forms can submit to
10. Inline event handlers (onclick=) blocked by nonce-based CSP

---

## 🚪 COOP
1. Header: `Cross-Origin-Opener-Policy: same-origin`
2. Prevents other sites getting window handle reference to your site
3. window.opener becomes null for cross-origin pages
4. Opened window cannot access window.opener either
5. Prevents tabnabbing attacks
6. Prevents frame-counting XS-leaks via window handle
7. Prevents window navigation attacks from other origins
8. Also applies to windows opened BY the website
9. Works alongside CORS and CSP as defense-in-depth
10. Does not affect same-origin window relationships

---

## ⚠️ MIXED CONTENT
1. HTTPS page loading resources over HTTP
2. **Active mixed content** (scripts, iframes, fetch) = BLOCKED
3. **Passive mixed content** (images, video, audio) = upgraded to HTTPS
4. Secure contexts cannot communicate with insecure contexts
5. Exception: postMessage API still works
6. Exception: top-level navigation still works
7. Exception: http://127.0.0.1 and http://*.localhost allowed
8. Browser shows warning or blocks mixed content
9. Mixed content weakens HTTPS security guarantees
10. All resources should use HTTPS on HTTPS pages

---

## 🕳️ NULL ORIGIN
1. Origin shown as "null" for file:// URLs
2. Origin shown as "null" for data:// URLs
3. Sandboxed iframes without allow-same-origin get null origin
4. Dangerous if server accepts null in CORS (allows any file:// page)
5. file://a.html cannot access file://b.txt (both null but isolated)
6. data: URLs used in img src are not script-executable directly
7. `<object data="data:text/html,...">` runs in null origin
8. Null origin cannot set cookies on real domains
9. Browser shows "null" in Origin request header for these cases
10. Never allow null origin in your CORS policy

---

## 🔄 DNS REBINDING
1. Attacker changes DNS after page loads to point to internal IP
2. Browser thinks it is still same origin (same domain)
3. JS can now fetch internal resources via the domain
4. Targets routers, IoT devices, local web servers
5. Precondition: no Host header validation on target server
6. Precondition: no HTTPS on target server
7. Fix: validate Host header and reject unexpected values
8. DNS rebinding framework: Singularity of Origin
9. TOCTOU risk: IP changes between DNS check and actual use
10. AWS metadata (169.254.169.254) can be targeted via SSRF similarly

---

## 🎭 CSRF
1. Forces victim browser to make unintended authenticated request
2. Works because cookies are sent automatically cross-site
3. Attack is blind (attacker cannot see the response)
4. Attacker can predict all request parameters
5. **CSRF token**: unique, secret, unpredictable, NOT stored in cookie
6. Requests with missing or wrong token are rejected
7. **SameSite=Lax**: blocks cross-site POST CSRF
8. **SameSite=Strict**: blocks all cross-site CSRF including GET navigation
9. Referer-based check is fragile (Referer can be suppressed)
10. Converting GET to POST does NOT prevent CSRF alone

---

## 💉 XSS
1. Injecting malicious JavaScript into a page executed in victim browser
2. **Reflected**: payload in URL, reflected back immediately
3. **Stored**: payload saved in DB, served to all visitors
4. **DOM-based**: payload written to DOM by client-side JS
5. Steal cookies: document.cookie sent to attacker server
6. HttpOnly prevents cookie theft via XSS
7. XSS bypasses ALL CSRF protections
8. Fix: htmlspecialchars($input, ENT_QUOTES) in PHP
9. Never insert untrusted data inside script tags directly
10. Stored XSS is more dangerous (no social engineering needed)

---

## 🖱️ UI ATTACKS
1. **Clickjacking**: transparent iframe over real button, victim clicks unknowingly
2. Fix for clickjacking: `Content-Security-Policy: frame-ancestors 'none'`
3. **Homograph attack**: lookalike Unicode characters in domain (Punycode xn--)
4. **RLO trick**: U+202E reverses text direction (harmless.exe.pdf → harmless.pdf.exe)
5. **Fullscreen abuse**: website enters fullscreen to fake browser UI
6. Fullscreen requires user gesture (activation) to enter
7. User activation needed for popups, fullscreen, clipboard write
8. User activation valid for ~5 seconds in Chromium
9. Status bar spoofing: JS rewrites link destination shown in status
10. Inception bar: mobile browser address bar replaced by fake one

---

## 🖱️ MOUSE ATTACKS
1. Hide cursor: `html { cursor: none; }`
2. **Cursorjacking**: draw fake cursor offset from real cursor position
3. Pointer lock: canvas.requestPointerLock() hides real cursor
4. Disable right-click: preventDefault on contextmenu event
5. Custom cursor max legitimate size: 32x32px
6. Larger custom cursor images are blocked by browsers
7. Disable text selection: preventDefault on selectstart event
8. Disable dragging: preventDefault on dragstart event
9. Pointer lock requires user activation to trigger
10. Used in games legitimately but abusable for UI deception

---

## 👣 TRACKING & FINGERPRINTING
1. Linking HTTP requests to the same user across websites
2. **Passive**: IP address, HTTP headers (impossible to detect)
3. **Active**: JS APIs querying screen, fonts, GPU, canvas
4. **Canvas fingerprinting**: render text → read pixels → unique hash per device
5. **JA3**: MD5 of TLS Client Hello parameters identifies HTTP library
6. **State partitioning**: cookies/storage isolated per top-level site
7. **CNAME cloaking**: subdomain CNAME to tracker bypasses blocklists
8. **Bounce tracking**: redirect through tracker before destination
9. Cookie banner: consent needed for tracking, NOT for auth/session cookies
10. Tor Browser: randomizes fingerprint, UTC timezone, 200x100px window rounding

---

## 🧩 BROWSER EXTENSIONS
1. **Service worker**: background script, no DOM access, has browser APIs
2. **Content script**: injected into web pages, has DOM access
3. Content script is restricted by the page's CSP
4. Content script can bypass CSP by modifying response headers
5. MV3 (Manifest v3) prohibits remotely hosted code
6. Attackers bypass MV3 via dynamic method invocation or embedded JS interpreter
7. Removing from Chrome Web Store does NOT remove from installed browsers
8. Most common attacks: history collection, ad injection, password stealing
9. Service worker and content script communicate via chrome.runtime.sendMessage
10. Extension permissions like debugger or tabCapture give very high access

---

## 🤖 BOTS & CAPTCHAS
1. robots.txt is advisory only, malicious bots ignore it
2. robots.txt can leak sensitive paths and directories
3. **CAPTCHA relay attack**: human solves on another site, answer sent to bot
4. **Honeypot**: hidden field bots fill but humans never see
5. **JA3**: identifies bot by TLS fingerprint of its HTTP library
6. Mouse movement analysis: humans curve, bots move straight or not at all
7. CAPTCHA bypass methods: OCR, AI solvers, human solver services
8. HTTP/2 fingerprinting identifies clients by handshake parameters
9. IP reputation: datacenter IPs, VPN IPs flagged as suspicious
10. Browser automation (Selenium) detectable via JS navigator properties

---

## 🔐 AUTHENTICATION
1. **bcrypt**: slow hashing function with adjustable cost parameter
2. **Salt**: per-user random value appended before hashing (prevents rainbow tables)
3. **Pepper**: app-wide secret stored separately (prevents cracking if DB leaked)
4. **Session fixation**: attacker sets known session ID → fix: session_regenerate_id(TRUE) after login
5. **Account enumeration**: different error messages reveal if email exists (GDPR violation)
6. Password reset link: one-time use, expires in 1 hour, unpredictable token
7. **PSD2**: 5 minute inactivity timeout required for online banking sessions
8. Cross-tab logout: set localStorage item, other tabs detect via storage event
9. Never block paste on password fields (bad practice)
10. Never enforce regular mandatory password changes

---

## 🔑 AUTHORIZATION
1. **RBAC**: role-based (admin/user/manager)
2. **ABAC**: attribute-based (role + department + time of day)
3. **ReBAC**: relationship-based (does user have manager role on this project)
4. **IDOR**: changing id=123 to id=124 to access another user's data
5. **EAR (Execution After Redirect)**: missing die() after header('Location:') lets code run
6. **UUID v4** = safe (122 random bits), **UUID v1** = unsafe (time and MAC based)
7. Capability URLs = treat like passwords (one-time, expirable, revocable)
8. Never enforce authorization only on client side (hidden buttons, readonly fields)
9. Trusting client-side cookie like Admin=false is dangerous
10. Enforce access control at every trust boundary, never assume caller checked

---

## 💾 SQL INJECTION
1. Untrusted input embedded directly in SQL query
2. **UNION**: read data from other tables (column count must match)
3. **Blind SQLi**: use SLEEP(5) to infer data via response timing
4. Fix: prepared statements with bind_param() separates code from data
5. LIKE wildcards % and _ must be handled manually even with prepared statements
6. LOAD_FILE('/etc/passwd') reads server files (needs FILE privilege)
7. INTO OUTFILE can write PHP webshell to web root
8. Never connect to database as root user
9. information_schema.tables lists all database tables
10. hashcat mode -m 300 cracks MySQL native password hashes

---

## ⚡ OS COMMAND INJECTION
1. User input passed to shell command: system("curl " . $_GET['url'])
2. Attacker appends: `example.com; rm -rf /` to run any command
3. Fix: escapeshellarg() wraps input in quotes and escapes special chars
4. Better fix: pcntl_exec() runs program directly without shell
5. Best fix: disable_functions=exec,system,shell_exec,passthru in php.ini
6. Validate input against strict whitelist (e.g., only allow valid URLs)
7. Use built-in PHP functions instead of shell commands where possible
8. Least privilege: run web server as low-privilege user
9. Input validation alone is not sufficient without other defenses
10. Attacker can chain commands with ; && || | characters

---

## 💻 CODE INJECTION
1. Input passed to eval() leads to arbitrary code execution
2. Can escalate to OS command execution
3. Fix: avoid eval() entirely in production code
4. Validate input against strict whitelist before any evaluation
5. Best practice: disable eval via php.ini if not needed
6. Can also occur in template engines (Server-Side Template Injection)
7. JSON.parse() is safe; eval() of JSON is not
8. Dynamic require() or include() of user input is also dangerous
9. Code injection = attacker's code runs with app's privileges
10. Often harder to detect than SQL injection in code review

---

## 📁 LOCAL FILE INCLUSION (LFI)
1. User-controlled path passed to include/require: include($_GET['page'])
2. Path traversal: ?page=../../etc/passwd reads arbitrary files
3. basename() strips directory traversal sequences (returns filename only)
4. Attacker can include uploaded image containing PHP code
5. Attacker can inject PHP into log files then include logs
6. Whitelist validation: only allow known safe filenames
7. Store included files outside web root when possible
8. RFI (Remote File Inclusion) = include remote URL (disabled by default in PHP)
9. Null byte injection (%00) used in older PHP to truncate extension
10. LFI can lead to full Remote Code Execution via log poisoning

---

## 📤 FILE UPLOAD VULNERABILITIES
1. Upload .php file → server executes it as code
2. Upload .svg file → XSS (SVG supports embedded JavaScript)
3. Double extensions: file.php.jpg may still execute as PHP
4. Case variation bypass: file.PHP instead of file.php
5. Fix: whitelist only safe extensions (jpg, png, pdf)
6. Use random unique filename (UUID) when storing file
7. Store files outside web root so they cannot be executed
8. Serve files via readfile() with authorization check
9. Never trust Content-Type header sent by client
10. Validate file content/magic bytes not just extension

---

## 📥 RETURNING UNTRUSTED DATA
1. `Content-Disposition: attachment` forces browser to download not render
2. `Content-Type: application/octet-stream` = generic binary download
3. `X-Content-Type-Options: nosniff` prevents browser MIME sniffing
4. nosniff also prevents CSP bypass via wrong MIME type
5. `<script src=...>` requires text/javascript MIME type with nosniff
6. Serve untrusted content from separate subdomain for isolation
7. Separate subdomain = different origin = cannot access main site cookies
8. Always set Content-Disposition for user-uploaded file downloads
9. nosniff should be set for entire website not just downloads
10. Google serves user content from googleusercontent.com (separate domain)

---

## 🌐 SSRF
1. Server makes HTTP request to attacker-specified URL
2. Targets loopback: http://127.0.0.1:8000/admin
3. Targets AWS metadata: http://169.254.169.254/latest/meta-data/
4. Targets internal network: http://intranet.company.com/
5. Fix: allowlist of permitted schemes, domains, IPs, ports
6. Resolve domains and block connections to private IP ranges
7. TOCTOU: DNS changes between validation and actual connection
8. Proxy outbound requests via non-privileged hosts
9. Blind SSRF: response not returned but request still made
10. XXE can be used to trigger SSRF via external entity HTTP URL

---

## 🔧 HPP (HTTP Parameter Pollution)
1. Submit duplicate parameters: ?price=100&price=1
2. Different servers pick first, last, or combine values
3. PHP uses last value, others may use first
4. Can bypass security checks by polluting expected parameter
5. Can override hidden form fields by adding same parameter in URL
6. WAF may check first occurrence while app uses second
7. Fix: be explicit about which parameter value to accept
8. Also possible in HTTP headers and JSON bodies
9. Luca Carettoni and Stefano di Paola introduced this at OWASP
10. Often combined with other attacks to bypass input validation

---

## 🏗️ HTML ONLY ATTACKS
1. **Open redirect**: meta refresh tag redirects to attacker site
2. **Dangling markup**: unclosed img src tag captures following page content
3. **Form injection**: inject form pointing to attacker to steal credentials
4. **DOM Clobbering**: HTML elements with id overwrite JS global variables
5. No JavaScript needed for these attacks (works even with CSP blocking JS)
6. Auto-filled username/password forms can be stolen via form injection
7. Dangling markup can steal CSRF tokens from page source
8. DOM clobbering: `<img name=cookie>` overwrites document.cookie access
9. CSP style-src restriction limits CSS injection data exfiltration
10. `<base href="https://attacker.com/">` hijacks all relative URLs on page

---

## 🔒 PERMISSION POLICY
1. HTTP header controlling which browser features page can use
2. `Permissions-Policy: camera=(), microphone=()` disables for everyone
3. Empty () = feature completely disabled
4. (self) = only allowed for same origin
5. ("https://example.com") = allowed for specific origin
6. Controls: camera, microphone, geolocation, fullscreen, payment, USB
7. Currently Chromium-only (not fully supported in Firefox/Safari)
8. Can be applied to iframes to restrict embedded content features
9. Replaces older Feature-Policy header
10. Important for iframed third-party widgets (prevent camera access)

---

## ❌ ERRORS (Information Disclosure)
1. `display_errors = off` in php.ini for production
2. Stack traces leak passwords, file paths, database structure
3. Disable directory listing: `Options -Indexes` in Apache config
4. .git directory exposed in web root = full source code leaked
5. .php~ .bak .swp files = editor backup files leak source code
6. PHP .inc files should not be directly accessible via web
7. Developer HTML comments can leak endpoints, credentials, logic
8. security.txt at /.well-known/security.txt = vulnerability reporting contact
9. Detailed SQL error messages reveal database schema to attacker
10. Use generic error pages (404, 500) with no technical detail in production

---

## 🎯 FINAL 10 LINES BEFORE EXAM
1. **Cookies**: Secure=HTTPS only, HttpOnly=no JS, SameSite=Lax=no cross-site POST, `__Host-`=Secure+Path=/+no Domain
2. **Origin** = scheme + host + port (ALL three must match)
3. **CSRF token** = unique, secret, unpredictable, NOT stored in cookie
4. **XSS fix** = htmlspecialchars() + HttpOnly cookies
5. **CSP nonce** = unique per response, blocks inline scripts
6. **Session fixation fix** = session_regenerate_id(TRUE) after login
7. **SQLi fix** = prepared statements + bind_param()
8. **IDOR** = changing id=123 to id=124 to access other user's data
9. **SSRF** targets 127.0.0.1 and 169.254.169.254
10. **EAR** = missing die() after header('Location:...')
