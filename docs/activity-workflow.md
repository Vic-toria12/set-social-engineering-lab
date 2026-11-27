# Activity workflow: Explore the Social Engineer Toolkit

## 1. Scope and authorization
- Use only the course-provided Kali and DVWA virtual machines.
- Confirm both machines are on the intended private/host-only lab network.
- Do not bridge the exercise to a public network or expose a listener externally.
- Use synthetic test data only. If the lab sheet provides example credentials, treat them as illustrative placeholders; never substitute a real password.
- Stop if the target is not the assigned DVWA VM or if authorization is unclear.

## 2. Prepare the environment
1. Start the Kali VM and the assigned DVWA VM.
2. Open a terminal in Kali.
3. Confirm the target address from your course lab configuration. The source activity gives `http://DVWA.vm/` and mentions `http://10.6.6.13/` as an alternative target address, with `10.6.6.1` as the Kali lab interface address. These values apply only if they match your current lab setup.
4. Open the DVWA login page in the browser and record the exact URL shown.
5. Take a screenshot of the lab topology/target page. Do not include unrelated personal information.

## 3. Launch and explore SET
The source worksheet describes starting SET from the Kali menu or terminal. For menu exploration, follow your instructor's lab environment instructions and record the displayed menu names and descriptions.

Record:
- SET main-menu options.
- Social-Engineering Attacks submenu options.
- The option described by the worksheet as creating infectious media.
- Website Attack Vectors categories and their descriptions.

Do not select options that deploy payloads, distribute phishing messages, or target systems outside the isolated exercise. Menu exploration is sufficient for the reconnaissance portion.

## 4. Understand the website-cloning demonstration
The worksheet describes a credential-harvesting demonstration against the course DVWA VM. This illustrates that a lookalike login page can expose submitted form fields.

For this workflow:
- Keep the demonstration inside the assigned private lab.
- Use only synthetic, disposable test values supplied or approved by the instructor.
- Do not use personal email addresses, reused passwords, actual account credentials, or other people's information.
- Do not create or distribute a phishing attachment/link outside the lab.
- Do not save or publish raw credential output. If the instructor requires proof, capture a redacted screenshot showing only that the test form submission was observed.

Because this repository is a reusable documentation workflow, it intentionally does not provide instructions for deploying a credential-harvesting page or distributing a phishing lure.

## 5. Capture and sanitize evidence
Save screenshots in `screenshots/` using the naming convention in `screenshots/README.md`.

Before saving:
- Crop to the relevant application window.
- Mask usernames, passwords, tokens, cookies, and IPs that are not meant to be public.
- Ensure no real personal information is visible.
- Add an entry to `evidence/evidence-log.csv`.

## 6. Analyze the outcome
Use `evidence/findings-template.md` to describe:
- What data a login form submission may expose.
- Why users may not notice a deceptive URL or page.
- The impact of credential disclosure.
- The controls that would reduce the risk.

## 7. Close out
- Stop the lab activity using the instructor's normal shutdown procedure.
- Exit the tools cleanly.
- Do not leave test services running.
- Review all files for secrets before committing to GitHub.
