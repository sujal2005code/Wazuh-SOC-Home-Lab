# SSH Brute-Force Detection and Prevention Using Wazuh

**Project Type:** SOC Home Lab  
**Category:** Detection Engineering | Incident Response | Linux Hardening  
**Status:** Completed

---

## 1. Project Overview

This project demonstrates an end-to-end SSH brute-force attack simulation, detection, investigation, and mitigation using Wazuh SIEM.

The objective was not just to generate an attack but to follow a SOC workflow: identify suspicious activity, investigate security alerts, trigger an automated response, and implement additional security hardening.

### Security workflow

1. Simulate an SSH brute-force attack using Hydra.
2. Detect suspicious authentication activity using Wazuh.
3. Investigate authentication failure events and detection rules.
4. Trigger Wazuh Active Response to block the detected source IP.
5. Disable password-based SSH authentication as an additional security layer.
6. Verify the implemented security controls.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Attacker | Kali Linux VM |
| Target | Ubuntu Server 24.04 |
| SIEM | Wazuh |
| Attack Tool | Hydra |
| Target Service | OpenSSH |
| Detection | Wazuh SSH authentication rules |
| Automated Response | Wazuh Active Response |
| Firewall Response | `firewall-drop` |

## 3. Attack Simulation

Used Hydra to simulate repeated SSH authentication attempts against the Ubuntu server using a password wordlist.

**Command used:**

```bash
hydra -l soc_t1 -P ~/wordlist/50-common-passwords-list.txt -t 2 -f -V ssh://192.168.73.129
```

**Command breakdown:**

- `-l`: Specifies the target username.
- `-P`: Specifies the password wordlist.
- `-t 2`: Uses two parallel tasks.
- `-f`: Stops after finding a valid login.
- `-V`: Displays individual login attempts.
- `ssh://`: Specifies SSH as the target service.

### Attack evidence

![Hydra SSH brute-force simulation](screenshots/01-hydra-attack.png)

## 4. Detection and Investigation

Wazuh collected authentication events from the Ubuntu agent and generated alerts for suspicious SSH activity.

Investigated the events through the Wazuh dashboard, focusing on authentication failures, repeated login attempts, rule severity, and successful authentication following failures.

### Important Wazuh alerts observed

| Rule ID | Level | Description |
|---|---:|---|
| 5760 | 5 | SSH authentication failed |
| 5763 | 10 | SSH brute-force trying to access the system |
| 2502 | 10 | User missed the password more than one time |
| 40112 | 12 | Multiple authentication failures followed by a success |

**Investigation finding:**

Rule 5763 was particularly important because it identified the brute-force activity at severity level 10.

Rule 40112 also highlighted a successful authentication following multiple failures, making it an important event to investigate rather than treating all failed attempts in isolation.

### SSH authentication events

![Wazuh SSH authentication events](screenshots/04-ssh-authentication-events.png)

### Brute-force detection – Rule 5763

![Wazuh brute-force detection](screenshots/05-brute-force-detection.png)

## 5. Automated Mitigation – Wazuh Active Response

After identifying the brute-force detection rule, configured Wazuh Active Response to execute the `firewall-drop` command when rule ID 5763 was triggered.

**Configuration added to the Wazuh manager:**

```xml
<active-response>
    <command>firewall-drop</command>
    <location>local</location>
    <rules_id>5763</rules_id>
    <timeout>180</timeout>
</active-response>
```

**Configuration explanation:**

- `command`: Executes the firewall-drop response.
- `location`: Runs the response locally on the agent that generated the alert.
- `rules_id`: Triggers the response when rule 5763 matches.
- `timeout`: Sets the temporary block duration to 180 seconds.

### Active Response configuration

![Wazuh Active Response configuration](screenshots/06-active-response-config.png)

### Firewall response evidence

Wazuh generated the following alert after the response:

**Rule ID: 651 — Host Blocked by firewall-drop Active Response**

This provided evidence that the Active Response mechanism executed. The firewall behavior was also tested separately in the lab.

![Firewall-drop Active Response alert](screenshots/07-firewall-drop-alert.png)

## 6. Additional Security Hardening – Disable Password Authentication

Automated blocking provides a response to suspicious activity. However, additional preventive controls are important.

As a second layer of protection, disabled password-based SSH authentication on Ubuntu.

### Step 1: Edit SSH configuration

```bash
sudo nano /etc/ssh/sshd_config
```

### Step 2: Disable password authentication

```ini
PasswordAuthentication no
```

### Step 3: Check SSH configuration files

Ubuntu may load additional configuration files from the SSH configuration directory.

Used the following command to inspect the settings:

```bash
sudo grep -rn "PasswordAuthentication" /etc/ssh/
```

The lab showed `PasswordAuthentication no` in the main SSH configuration and the cloud-init configuration file.

### Step 4: Verify effective configuration

```bash
sudo sshd -T | grep passwordauthentication
```

Expected output:

```text
passwordauthentication no
```

### Step 5: Validate configuration syntax

```bash
sudo sshd -t
```

### Step 6: Reload SSH service

```bash
sudo systemctl reload ssh
```

Disabling password authentication prevents password-based SSH login attempts while allowing properly configured SSH key authentication.

### SSH hardening evidence

![Ubuntu SSH password authentication configuration](screenshots/08-ssh-hardening.png)

## 7. Successful SSH Authentication Before Hardening

A successful SSH login was also observed during the lab.

This was useful for understanding the relationship between failed authentication attempts and successful access.

![Successful SSH login before hardening](screenshots/02-ssh-login-before-hardening.png)

## 8. Defense-in-Depth Implementation

| Security layer | Implementation | Purpose |
|---|---|---|
| Detection | Wazuh SIEM | Identify suspicious SSH activity |
| Automated response | Wazuh Active Response | Automatically initiate a response |
| Network protection | `firewall-drop` | Temporarily block the detected source IP |
| Host hardening | Disable password authentication | Prevent password-based SSH authentication |

The combination of detection, automated response, and preventive hardening demonstrates a defense-in-depth approach.

## 9. Key Learnings

Through this project, I gained practical experience with:

- Simulating SSH brute-force attacks using Hydra.
- Understanding Linux SSH authentication logs.
- Investigating Wazuh alerts and rule severity.
- Understanding Wazuh detection rule IDs.
- Configuring Wazuh Active Response.
- Automating firewall-based blocking.
- Hardening SSH authentication.
- Applying defense-in-depth security principles.
- Following an end-to-end SOC investigation workflow.

## 10. Future Improvements

Potential improvements for future lab exercises:

- Investigate false positives in brute-force detection.
- Develop custom Wazuh detection rules.
- Explore additional Active Response scenarios.
- Monitor other Linux authentication attacks.
- Expand detection and response testing to Windows endpoints.

## 11. Conclusion

This project demonstrated an end-to-end SSH brute-force detection and prevention workflow using Wazuh.

Starting with attack simulation, I investigated the generated alerts, configured automated firewall response, and implemented SSH authentication hardening as an additional security layer.

The main takeaway was understanding how SIEM detection, incident response, and host-level security controls work together in a practical SOC environment.

**Environment:** Authorized personal home lab.