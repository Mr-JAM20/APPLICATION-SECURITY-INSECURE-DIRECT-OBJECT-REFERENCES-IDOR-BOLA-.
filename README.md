# APPLICATION-SECURITY-INSECURE-DIRECT-OBJECT-REFERENCES-IDOR-BOLA-.
Insecure Direct Object References (IDOR), also known in the API context as Broken Object Level Authorization (BOLA), is an access control flaw. It happens when an app exposes internal resource IDs (like database keys or file names) and fails to check if the user is allowed to see or change that item
* Vulnerability Category: Broken Access Control (OWASP A01:2021)
* Target Environment: PortSwigger Web Security
* Core Tools Used: Burp Proxy, Burp Repeater
## Methodology & Execution
* Initiated a customer service live chat instance to trace the application’s file generation logic.
* Captured the document download trigger event within the Proxy HTTP History logging dashboard: GET /download-transcript/2.txt.
* Transferred the network package to Burp Repeater to manually alter the object pointer identifier from 2.txt to 1.txt.
### ANALYSIS.
* Upon submitting the modified object path parameter, the server returned an unrestricted 200 OK payload containing the private chat history of a separate user context, leaking plaintext system passwords
#### Impact & Remediation
* **Impact:** Horizontal/Vertical authorization bypass lets users access unauthorized data silos, leading to mass data exfiltration.
* **Remediation:** Implement robust server-side access control validation checks (ABAC/RBAC) ensuring object owners match the active session token.
