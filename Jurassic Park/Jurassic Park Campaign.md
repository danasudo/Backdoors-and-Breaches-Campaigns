## Introduction: 
You are all employees at a biological preserve and amusement park located on an island off the coast of Costa Rica. There’s a tropical storm raging outside. Many workers have already evacuated to the mainland. You receive a notification that a few of the park’s monitoring and control systems are offline. 

## Initial Compromise: Insider Threat 
The cards listed in this section will reveal the Initial Compromise attack card. 

### User and Entity Behavior Analytics (UEBA)
**Success:** You take a look at your User and Entity Behavior Analytics tool. One account belonging to the park's lead programmer is logging in at 2 a.m., touching systems outside its normal pattern, and querying embryo storage data it has never accessed before. The call is coming from inside the house: Insider Threat!

**Failure:** UEBA flags dozens of anomalies, but in a park full of contractors working odd shifts, the tool can't separate signal from noise. You close the dashboard with no clear answers.

### Active Defense and Cyber Deception 
**Success:** Your honeypot, a juicy file labeled "Embryo_Inventory_MASTER.xlsx," was opened. The access came from the lead programmer's workstation, using his own credentials. The thief walked right into the trap. Insider Threat!

**Failure:** Your decoy files sit quietly where you left them. No one has touched them, and nothing has tripped. You check again an hour later with the same result.

### Endpoint Analysis 
**Success:** After conducting forensics on the lead programmer's workstation, you find a hidden file with contact information for your company’s biggest competitor, Biosyn. The attacker was a trusted employee. Insider Threat!

**Failure:** The workstation was re-imaged as part of a routine refresh. The drive is clean and you have nothing to analyze.

### Security Information and Event Management (SIEM) Log Analysis 
**Success:** You review the Datadog logs and find authentication events from the lead programmer's account at odd hours, followed by changes to access permissions to the embryo storage room. It's an inside job. Insider Threat!

**Failure:** You review the Datadog logs only to find that your log retention has been misconfigured and logs are being automatically purged. Nothing useful remains.

### Permissions Audit 
**Success:** The audit shows the lead programmer holds broad developer access across the park’s systems, including code repositories and deployment tooling. That’s more reach than one person should have. The attacker was someone you trusted with the keys to the kingdom. Insider Threat!

**Failure:** The audit returns thousands of group memberships and nested roles, and the team can't untangle them in time. The audit is inconclusive.

## Pivot & Escalate: Local Privilege Escalation
The cards listed in this section will reveal the Pivot & Escalate attack card. 

### Endpoint Analysis
**Success:** On the control-room server, you find a regular user account that suddenly started running commands with full administrator rights it was never granted. Someone with limited access gave themselves the run of the park. Local Privilege Escalation!

**Failure:** The control-room server is too critical to take offline, so your analysts can't get a clean forensic image. The window to examine it closes.

### Consequence-Driven Threat Hunting
**Success:** You start from the worst-case outcome, systems down and doors unlocked, and work backward. The trail leads to a single process on the control-room server running as root that was launched from a developer account. The attacker climbed from a regular user to full control of the system. Local Privilege Escalation!

**Failure:** You build the hunt around the worst case, but the telemetry you need to follow each step back isn't there. Every lead ends at a gap, and the hunt stalls.

### User and Entity Behavior Analytics (UEBA)
**Success:** UEBA flags the lead programmer's account. It normally runs development tasks with limited rights, but it suddenly issued a string of commands as root on a server it had never administered before. Local Privilege Escalation!

**Failure:** Risk scores for the control-room accounts haven't changed, and nothing crosses the alert threshold. The dashboard is quiet.

## C2 & Exfil: Exfiltration over Physical Medium
The cards listed in this section will reveal the C2 & Exfil attack card. 

### Endpoint Analysis 
**Success:** You conduct endpoint analysis of the cold-storage control workstation and find that the inventory application recorded fifteen embryo canisters checked out with no matching work order. Something physical left the lab, and the evidence points to a Barbasol shaving cream can with a false bottom. Exfiltration over Physical Medium!

**Failure:** The workstations you checked weren’t set up to record inventory or device activity. The history is blank, and nothing is recorded either way.

### Site Walkthrough 
**Success:** Walking the lab, you find a Barbasol shaving cream can in the break room with a false bottom. Someone smuggled embryos out in plain sight. Exfiltration over Physical Medium!

**Failure:** You're turned back at the lab doors because the access logs are on a system that's currently down, and no one on shift can authorize entry. All you see are a few raptors and a lot of closed doors.

### Employee Interviews 
**Success:** A lab tech recalls seeing the lead programmer leaving the embryo cold-storage unit with a can of shaving cream. The embryos were smuggled out in a Barbasol can. Exfiltration over Physical Medium!

**Failure:** With the storm raging, most of the staff have already evacuated to the mainland. There’s almost no one left to talk to.

## Persistence: Event Triggered Malware
The cards listed in this section will reveal the Persistence attack card. 

### Endpoint Analysis
**Success:** On the control-room server you find a hidden script wired into the system's startup and login hooks. It lies dormant until a specific condition is met, then fires and disables the park's security systems. Anyone who tries to get back in gets taunted: "Ah ah ah, you didn't say the magic word." Event Triggered Malware!

**Failure:** You search the endpoint thoroughly but find nothing out of the ordinary. The system looks as clean as the day the park opened.

### Endpoint Security Protection Analysis
**Success:** Your EDR flagged an unsigned script that registered itself to run when a specific condition is met. It lies dormant, then executes the instant the condition is satisfied, and it was quarantined once only to reappear. Something is waiting for its moment. Event Triggered Malware!

**Failure:** Your EDR is in monitor-only mode, and park policy exempts a long list of internal tooling from blocking. The console shows no alerts, no detections, and nothing to act on. "Hold onto your butts."

### SIEM Log Analysis
**Success:** The logs show a process executing at the same moment a specific system condition was met, every time, with identical behavior. It was spawned by a system hook rather than a user, and it immediately stopped security services. Something is lying in wait and firing on cue. Event Triggered Malware!

**Failure:** The audit policy on those systems doesn't capture the events you're looking for. The query returns zero results.

## Procedures that reveal the attack chain: 
* Active Defense and Cyber Deception
* Consequence-Driven Threat Hunting
* Employee Interviews 
* Endpoint Analysis x4
* Endpoint Security Protection Analysis 
* Permissions Audit
* Security Information and Event Management (SIEM) Log Analysis x2
* Site Walkthrough 
* User and Entity Behavior Analytics (UEBA) x2

## Established Detections:
* User and Entity Behavior Analytics (UEBA)
* Security Information and Event Management (SIEM) Log Analysis
* Endpoint Analysis 

## Other Detections: 
The Detection Cards listed in this section do not reveal any of the Attack Cards. 
* **Shodan Review:** It’s 1993. Shodan won’t launch until 2009. You have a fax machine and a phone book.
* **Network Threat Hunting:** You hunt through the park’s network traffic for hours. Everything you find is explainable: tour vehicle telemetry, camera feeds, and a lot of chatter from the raptor paddock sensors. Nothing stands out.
* **Firewall Log Analysis:** The firewall logs only show steady, expected traffic. No blocked connections, no unusual destinations.
* **Application Runtime Analysis:** The park’s core applications and control software are still offline. You can’t watch what isn’t running.
* **Firewall Log Review:** You review the firewall rule set and recent logs. Rules are tidy, changes are documented, and nothing looks out of place.
* **Server Analysis:** You try to examine the park’s servers, but the storm has knocked out remote management and the server room is a long, wet walk away. You’ll have to try later.
* **Memory Analysis:** You try to capture memory from the systems you suspect, but the tooling won’t run on these old machines. Nothing comes back.
* **Protocol Analysis:** You review traffic at the packet level, but nothing suspicious shows up. 
* **Physical Security Review:** You go to review badge logs, camera coverage, and door controllers, but the entire security system is down. 
* **Cloud Identity and Entitlement Management (CIEM):** Cloud computing doesn’t exist yet (it’s 1993).
* **Software Bill of Materials (SBOM) Analysis:** Software bills of materials won’t be a thing for decades.
* **Isolation:** You isolate the systems you believe are affected. Nothing changes, and no new alerts fire. You’ve lost uptime and learned nothing.
* **Cloud Security Information and Event Management (SIEM) Log Analysis:** Cloud computing doesn’t exist yet (it’s 1993).
* **Workload Protection:** Containers won’t be a thing for decades. You have a server rack and a lot of cables.
* **Crisis Management:** You activate the crisis plan, assemble the team, and brief leadership. It’s good for coordination and morale, but it doesn’t get you any closer to understanding what happened. 
* **Cloud Event Log Analysis:** Cloud computing doesn’t exist yet (it’s 1993).
* **Sequence of Events (SOE) Analysis:** You build a timeline from the available data, but the events you have are routine. The timeline is accurate and tells you nothing.

# Injects: 
* “Hold onto your butts.” Everyone rolls. The lowest roller loses a turn, and the highest gains one.
* Life finds a way. The attacker’s Persistence card, if revealed, must be re-confirmed with a second successful procedure.
* A surviving lab tech remembers seeing something odd. Defenders may use Employee Interviews this turn without spending a turn. Roll as normal.
* The T. rex breaks through the paddock fence and takes out the power. Defenders lose one turn.
* The jeep with your best analyst is stuck in a tree. One defender sits out a turn.
* The lights go out. Next turn, defenders must pick a procedure from only two options chosen by the Incident Captain. This creates a puzzle, rather than a penalty.
