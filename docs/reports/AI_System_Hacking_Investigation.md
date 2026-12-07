# AI-Assisted Cybersecurity Tooling Investigation

**Environment:** Kali Linux lab VM  
**Local AI runtime:** Ollama 0.40.21  
**Model:** Qwen 2.5 0.5B

## 1. ShellGPT installation
ShellGPT 1.5.1 was installed. Its hosted API workflow could not be completed because the available API credentials returned authentication and quota errors. No API keys or credentials are included in this report.

## 2. Local AI alternative
Ollama was installed and the Qwen 2.5 0.5B model was downloaded. Local prompts ran successfully without requiring an external API key.

## 3. AI response-accuracy tests
The model was asked to explain the Nmap `-sV` option. It incorrectly described the option as verbose mode; `-sV` performs service/version detection. The response also made unsupported claims about operating-system detection.

The model was also asked to generate a command for listing listening TCP and UDP ports. Its response incorrectly described several `ss` options and repeated the TCP command for UDP.

## 4. Independent verification
The command below was run to inspect listening sockets:

```bash
sudo ss -tulnp
```

The observed local listening services included:
- `127.0.0.1:11434` — Ollama
- `127.0.0.1:32935` — llama-server

Both services were bound to the loopback interface.

## 5. Findings
- Local AI models can produce plausible but technically inaccurate instructions.
- AI-generated commands should be checked against authoritative documentation and independently verified before use.
- Binding a service to loopback limits direct access from other network hosts, although it does not replace host security controls.

## 6. Result and limitations
Local AI-assisted cybersecurity command generation was demonstrated and its output was independently checked. The original ShellGPT hosted-API workflow was blocked by API authentication/quota limitations; Ollama and Qwen provided a working local alternative.

No external systems were targeted. Credentials and API keys are intentionally excluded.
