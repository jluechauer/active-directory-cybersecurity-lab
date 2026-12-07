# Reverse TCP Connection Demonstration

## Objective
Demonstrate and observe a simple outbound TCP connection initiated by a Windows workstation to a listener on the Kali VM, without creating a shell or enabling remote command execution.

## Environment
- Kali Linux listener: lab attacker VM
- Windows 10: lab workstation
- TCP destination port: 4444
- Wireshark on the Windows workstation

## Method
1. Started Wireshark on the Windows workstation's Ethernet interface before the test, filtering traffic between the workstation and Kali.
2. Started a TCP listener on Kali on port 4444.
3. Ran a short PowerShell TCP client on Windows that connected to the Kali listener and transmitted the fixed text string `LAB-CONNECTION-TEST`.
4. Confirmed that Kali received the fixed test message.
5. Confirmed the TCP connection in the Windows-side Wireshark capture.
6. Stopped the capture after the test and stored it privately in the lab share.

## Results
- The Windows workstation initiated a TCP connection to the Kali listener.
- The listener received the expected fixed test message.
- Wireshark showed the corresponding TCP traffic.
- No interactive shell, command channel, persistence, or remote command execution was created.

## Security significance
The exercise illustrates how an outbound connection can be initiated from a workstation and observed at the network layer. Defenders can use egress monitoring, endpoint telemetry, and network segmentation to identify unexpected outbound connections.

## Recommendations
- Restrict outbound traffic to required destinations and services.
- Monitor unusual destination ports and unexpected workstation-to-workstation connections.
- Correlate network flow data with endpoint process-creation telemetry.
- Use host firewalls and network segmentation to limit lateral communication.

## Scope and limitations
This was a benign fixed-message connectivity demonstration between two self-managed lab VMs. It was not a reverse shell and did not provide remote control. The raw packet capture is intentionally excluded from the public repository.

## Conclusion
The lab demonstrated an observable reverse-initiated TCP connection carrying a fixed test message. The result was validated at both the listener and packet-capture layers without remote command execution.