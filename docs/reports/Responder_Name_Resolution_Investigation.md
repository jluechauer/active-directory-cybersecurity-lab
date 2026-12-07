# LLMNR and mDNS Name-Resolution Observation

## Objective
Observe multicast name-resolution traffic generated within the isolated lab and understand how local name-resolution protocols may expose systems to spoofing risks.

## Environment and tools
- Windows 10 domain-joined workstation (target-side observation)
- Kali Linux running Responder 3.2.2.0
- Wireshark
- VirtualBox isolated lab network

## Method
1. Started Wireshark on the Windows workstation's Ethernet interface before generating the test traffic. The display/capture filter focused on UDP ports 5355 (LLMNR) and 5353 (mDNS).
2. Started Responder on Kali in **Analyze Mode** (`-A`), with poisoning disabled.
3. Generated controlled name-resolution activity from the Windows workstation by testing connectivity to the lab domain controller by hostname.
4. Observed LLMNR and mDNS packets in Responder and Wireshark.
5. Stopped the capture after the observation and retained the raw files privately in the lab share.

## Results
- Multicast DNS and LLMNR traffic was observed from the Windows workstation.
- Wireshark recorded 12 matching packets during the observation.
- Responder Analyze Mode reported the name-resolution activity without poisoning responses.
- No credential capture, password cracking, or name-resolution poisoning was performed.

## Security significance
LLMNR and similar fallback name-resolution mechanisms can create opportunities for spoofing when clients trust local network responses. Passive observation helps identify whether these protocols are active on a network.

## Recommendations
- Disable LLMNR where it is not required.
- Review mDNS use according to the environment's needs.
- Prefer reliable DNS configuration and monitor unexpected name-resolution responses.
- Segment networks and apply endpoint protections that reduce credential exposure.

## Scope and limitations
This was passive observation in a self-managed lab. Responder poisoning functionality was not enabled. No credentials were captured. Raw packet captures are excluded from the public repository because they can disclose internal metadata.

## Conclusion
The lab confirmed that LLMNR and mDNS traffic was present and observable. The exercise was limited to passive analysis and did not attempt poisoning or credential collection.