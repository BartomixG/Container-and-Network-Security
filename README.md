# Container and Network Security

A university cybersecurity project exploring how network and container misconfigurations can combine into a multi-stage attack, followed by defensive hardening and validation.

**Course:** Fundamentals of Cybersecurity (PCYB), Warsaw University of Technology  
**Semester:** Winter 2026/2027 (26Z)  
**Team:** Anonymous telekomunex  
**Status:** Planning and lab preparation — implementation and experimental results will be added progressively.

## Project objectives

The project follows two stages:

1. **Red Team:** build a deliberately vulnerable laboratory, reproduce the planned attack chain and collect evidence.
2. **Blue Team:** analyse the weaknesses, implement defensive controls and repeat relevant tests to evaluate their effectiveness.

The goal is to connect practical infrastructure engineering with security analysis: understand the conditions that enable each step, document its impact and evaluate how defensive changes affect the outcome.

> This repository describes an educational lab. Experiments are intended exclusively for isolated, authorised systems using synthetic data and test credentials. Vulnerable configurations are not suitable for production deployment.

## Planned laboratory

The initial design consists of three machines connected within a controlled laboratory network.

| Machine | Role | Planned responsibilities |
| --- | --- | --- |
| 1 | Docker host / target | Run the container environment and database targeted by the experiment. |
| 2 | Client | Connect to the target container through intentionally unencrypted Telnet. |
| 3 | Attacker / analysis workstation | Perform controlled traffic interception, investigate container isolation weaknesses and receive test data through the DNS-based exfiltration scenario. |

The exact operating systems, network addressing, container layout and database configuration will be documented as the implementation develops.

Telnet is included deliberately to demonstrate the consequences of transmitting credentials without encryption. The container-escape scenario investigates excessive access to the Docker daemon through an exposed Docker socket.

## Red Team: planned attack chain

The scenario links four techniques described in the project proposal:

| Step | Technique | MITRE ATT&CK | Purpose in the lab |
| --- | --- | --- | --- |
| 1 | ARP cache poisoning | [T1557.002](https://attack.mitre.org/techniques/T1557/002/) | Redirect client–target traffic through the attacker machine. |
| 2 | Network sniffing | [T1040](https://attack.mitre.org/techniques/T1040/) | Inspect unencrypted Telnet traffic and demonstrate exposure of test credentials. |
| 3 | Escape to Host | [T1611](https://attack.mitre.org/techniques/T1611/) | Investigate how Docker socket access can extend control beyond the original container. |
| 4 | Exfiltration over an unencrypted non-C2 protocol | [T1048.003](https://attack.mitre.org/techniques/T1048/003/) | Demonstrate extraction of synthetic database records through DNS queries. |

These steps form the proposed scenario, not a claim that exploitation has already succeeded. Each experiment will document its prerequisites, observations and limitations.

### DNS exfiltration comparison

The project will compare two variants:

- **Low throughput:** less frequent queries, potentially with variable intervals.
- **High throughput:** more frequent queries to transfer the test data faster.

The proposal includes splitting data into fragments and using Base32 encoding for transport in DNS labels. The experiments will examine the trade-off between transfer speed and observable network activity. Claims about detectability will be based on collected evidence.

## Blue Team: planned defensive work

The defensive stage will begin with an analysis of the weaknesses demonstrated during the Red Team experiments, followed by a security audit, selection of controls, implementation and documentation.

Candidate controls and extensions include:

- replacing unencrypted administrative access with SSH;
- removing unnecessary Docker socket access and reducing container privileges;
- vulnerability scanning and review of configuration weaknesses;
- deploying the environment in Kubernetes and defining network policies;
- evaluating load balancing as part of the deployment design;
- collecting evidence and repeating the relevant experiments after hardening.

**Kubernetes, vulnerability scanning, network policies and load balancing are planned extensions; they are not implemented features of the current repository.** The final defensive design will depend on the audit findings. Load balancing will be evaluated for traffic distribution and availability, rather than treated as a substitute for security controls.

## Team and responsibilities

| Team member | Primary responsibilities |
| --- | --- |
| Bartłomiej Gorski | Infrastructure, virtual machines, containerisation and Escape to Host scenario. |
| Natalia Regulska | Data extraction and DNS exfiltration. |
| Patryk Malinowski | Traffic analysis, network sniffing and ARP poisoning. |

## Planned schedule

The dates below reproduce the team's PitStop proposal dated **23 October 2026**. They are planning milestones and may be revised; they should not be treated as independently verified course submission deadlines.

| Period | Planned milestone |
| --- | --- |
| 20–31 October 2026 | Prepare machines, containers and detailed attack scenarios. |
| 1–8 November 2026 | Conduct Red Team experiments and collect evidence. |
| 9–17 November 2026 | Analyse findings and prepare the offensive-stage report. |
| 17–29 November 2026 | Analyse vulnerabilities and prepare a security audit. |
| 30 November–13 December 2026 | Evaluate defensive approaches. |
| 14–23 December 2026 | Implement and document selected defensive measures. |

## Progress and expected deliverables

- [x] Define the initial scenario and allocate team responsibilities.
- [ ] Prepare and document the isolated laboratory.
- [ ] Implement and validate the Red Team scenarios.
- [ ] Compare the two DNS exfiltration variants.
- [ ] Collect sanitised packet captures, logs and experimental findings.
- [ ] Complete the security audit and select defensive controls.
- [ ] Implement hardening and repeat relevant tests.
- [ ] Publish a comparison of the vulnerable and hardened environments.

Future commits will add infrastructure configuration, setup instructions, experimental evidence and reports. This initial README documents the intended scope; the repository does not yet provide a runnable lab or validated results.

## References

The project scope is based on the team's **PCYB PitStop proposal**, dated 23 October 2026.

- [MITRE ATT&CK — Network Sniffing](https://attack.mitre.org/techniques/T1040/)
- [MITRE ATT&CK — ARP Cache Poisoning](https://attack.mitre.org/techniques/T1557/002/)
- [MITRE ATT&CK — Escape to Host](https://attack.mitre.org/techniques/T1611/)
- [MITRE ATT&CK — Exfiltration Over Unencrypted Non-C2 Protocol](https://attack.mitre.org/techniques/T1048/003/)
- [Akamai — What is DNS Data Exfiltration?](https://www.akamai.com/glossary/what-is-dns-data-exfiltration)
