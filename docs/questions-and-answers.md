# Lab questions and answer worksheet

Fill in answers based on the menu descriptions and observations in your own lab. The prompts below follow the uploaded activity sheet.

## Part 1 — Launching SET and exploring the toolkit

### 1. Which option creates a DVD or USB thumb drive that will autorun malicious software when inserted into the target device?
**Your answer:**  
[Write the exact option name/number shown by your SET version.]

### 2. How could this functionality be used in a penetration test?
**Your answer:**  
In a formally authorized, controlled assessment, an assessor could evaluate whether removable-media controls, endpoint protection, and staff awareness prevent execution of untrusted content. Any test media must be harmless, approved in writing, and used only on designated test systems.

## Part 2 — Website attack vectors

### 3. Which type of attack would be selected in the worksheet to create a cloned website to obtain login credentials?
**Your answer:**  
[Record the menu category named in your lab worksheet and explain its purpose at a high level.]

### 4. Which method enables a custom website to be used for the exercise?
**Your answer:**  
[Record the method name displayed by your SET version.]

### 5. What is the URL of the DVWA login screen?
**Your answer:**  
[Record the actual URL shown in your isolated lab browser. The worksheet references `http://DVWA.vm/` and, if name resolution fails, `http://10.6.6.13/`. Confirm against your VM configuration.]

## Part 3 — Capturing and viewing information

### 6. What URL appears in the browser during the controlled demonstration? Is it the same as the original DVWA URL?
**Your answer:**  
[Describe the address bar observation. Do not publish any public-facing lure URL.]

### 7. What URL appears after the synthetic form submission? Is it the same as the original DVWA URL?
**Your answer:**  
[Describe what your lab actually displayed.]

### 8. What happened?
**Your answer:**  
[Explain whether the browser displayed a redirect and what the terminal reported, without copying any submitted values.]

### 9. What information did the cloned web page gather?
**Your answer:**  
A login form may submit fields such as a username, password, button value, and hidden form token. In this exercise, report only the field names and redact all values.

### 10. What could a penetration tester do with this information?
**Your answer:**  
A tester can use the observation as evidence that credentials or authentication-related form data may be exposed to a deceptive page. The tester should document the risk, avoid reusing or testing any real credentials, securely delete test data, and recommend controls such as phishing-resistant MFA, password-manager use, user awareness, URL verification, secure web filtering, and monitoring.

## Reflection

### 11. How could an ethical hacker use this procedure in a test?
**Your answer:**  
An ethical hacker could conduct a pre-approved, scoped simulation to measure organizational susceptibility to deceptive login pages, assess technical controls, and improve security awareness. The test should use synthetic accounts, clear rules of engagement, minimal data collection, secure evidence handling, and a debrief with practical remediation.
