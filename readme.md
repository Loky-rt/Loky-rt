# Loky-rt

### Red Team Operator | Offensive Security Researcher | Tool Developer

Operador del Equipo Rojo especializado en el funcionamiento interno de Windows and Linux, investigación de técnicas de evasión y desarrollo de herramientas ofensivas. Creación de implantes C2, sistemas para eludir EDR y herramientas de movimiento lateral

---

## Certifications

| Certification | Issuer |
|:---|:---|
| Certified Red Team Operator (CRTO) | Zero Point Security |
| Certified Red Team Lead (CRTL) | Zero Point Security |
| BOF Development & Tradecraft | Zero Point Security |

---

## Areas of Focus

- **Red Team Operations:** Adversary simulation, infrastructure operations, and post-exploitation.
- **Active Directory:** Windows domain environments, enumeration, lateral movement, and attack paths.
- **Linux Internals:** Process management, system internals, and post-exploitation techniques.
- **C2 Development:** Custom Command and Control agents, communication protocols, and framework integration.
- **Offensive Tool Development:** Custom implants, BOFs, loaders, and execution techniques.
- **Low-Level Development:** C, Linux internals, cross-platform development, and binary execution.

---

## Featured Projects

### NaxDarks
Linux agent for AdaptixC2, featuring custom communication transports, multi-architecture support, and an integrated RISC-V execution environment for ELF BOFs.

### ELF-BOF SDK
A standalone, agent-agnostic SDK for developing ELF Beacon Object Files, designed to simplify BOF development and integration into custom offensive tooling.

### Linux BOF
A collection of Beacon Object Files for Linux environments, focused on post-exploitation capabilities and offensive operations.

### LLM-BRIDGE
An AI-powered assistant for AdaptixC2 that enables interaction with C2 agents through natural language and tool calling.

### Collection-BOF-Adaptix
A collection of BOFs designed to extend the capabilities of AdaptixC2.

---

## Selected Research & Engineering

### RISC-V BOF Execution

Research and implementation of an integrated RISC-V execution environment within NaxDarks to execute ELF BOFs compiled for RISC-V.

The implementation explores an alternative approach to executing Linux BOFs through an embedded instruction-set interpreter, without relying on external shared libraries or traditional ELF loading mechanisms.

Key areas:

- RV64IMA architecture and cross-compilation.
- Embedded RISC-V virtual machine integration.
- ELF BOF execution through instruction interpretation.
- Memory management and guest execution environment.
- Comparison between native ELF BOF execution and RISC-V interpretation.

### ELF-BOF SDK

Development of a standalone SDK focused on providing an agent-agnostic foundation for ELF BOF development.

The goal is to decouple BOF development from specific C2 frameworks or agent implementations, making it easier to build and integrate reusable offensive capabilities across different environments.

Key areas:

- Agent-independent SDK architecture.
- ELF BOF development and execution interfaces.
- Reusable development components.
- Integration with custom Linux agents and offensive tooling.

### Cross-Architecture Development

Research and development of offensive tooling targeting multiple architectures and operating systems, with emphasis on portability, compatibility, and execution environments.

---

## Technologies & Tools

**Programming & Development**

`C` `Go` `Python` `Bash`

**Operating Systems**

`Linux` `Windows`

**Offensive Security**

`AdaptixC2` `Active Directory` `BOF Development` `Post-Exploitation` `Adversary Simulation`

**Development Environments**

`GCC` `LLVM` `Cross-Compilation` `Git` `Linux Internals`

---

## Current Research Interests

- Custom C2 agent development and architecture.
- Linux and Windows post-exploitation techniques.
- Cross-architecture offensive tooling.
- BOF execution and alternative execution environments.
- Agent-agnostic offensive development frameworks.
- Adversary simulation and realistic attack infrastructure.

---

## GitHub Statistics

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Loky-rt&show_icons=true&theme=transparent&hide_border=true&title_color=E63946&icon_color=E63946&text_color=9CA3AF)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Loky-rt&layout=compact&theme=transparent&hide_border=true&title_color=E63946&text_color=9CA3AF)

---

<p align="center">
  <i>Building tools. Exploring internals. Simulating adversaries.</i>
</p>
