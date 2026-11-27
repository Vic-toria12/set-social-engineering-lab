# Remediation guidance

## Risk
A deceptive login page can persuade a user to submit authentication data to an unintended destination. Captured credentials may enable account takeover, lateral movement, data theft, or further compromise if passwords are reused.

## Recommended controls
1. **Phishing-resistant MFA:** Prefer FIDO2/WebAuthn security keys or passkeys for privileged and high-risk accounts.
2. **Password managers:** Encourage password managers that autofill only on the legitimate domain.
3. **User awareness:** Train staff to inspect domains, question unexpected login prompts, and report suspicious messages.
4. **Email and web protection:** Apply URL filtering, attachment sandboxing, anti-phishing controls, and domain protection (SPF, DKIM, DMARC).
5. **Least privilege:** Limit account permissions and separate administrator accounts from everyday accounts.
6. **Credential hygiene:** Block known-compromised passwords, discourage password reuse, and reset credentials if exposure is confirmed.
7. **Monitoring:** Alert on suspicious authentication patterns, unusual geolocation/device activity, and repeated failed logins.
8. **Incident response:** Provide a clear reporting path; revoke sessions and rotate affected credentials when necessary.
9. **Removable-media controls:** Disable autorun/autoplay where appropriate, restrict unknown USB devices, and use endpoint protection.
10. **Secure assessment handling:** Collect the minimum evidence necessary, redact secrets, restrict access, and securely delete test data after approval.

## Validation
After remediation, conduct a separately authorized retest using synthetic accounts. Record whether the controls prevented or detected the simulated activity. Do not test against real user credentials.
