# 🔐 Desafio DIO Santander - Cyber Security

## 📌 Descrição do Projeto

Este repositório documenta a execução de um laboratório prático de **testes de intrusão controlados** (ethical hacking), simulando ataques de força bruta e password spraying contra ambientes vulneráveis, utilizando o **Kali Linux** e a ferramenta **Medusa**, além do **Hydra** e **enum4linux**.

> ⚠️ **Aviso:** Todos os testes foram realizados em ambiente controlado e isolado (rede Host-Only no VirtualBox), com fins exclusivamente educacionais.

---

## 🖥️ Ambiente do Laboratório

| Componente | Detalhes |
|---|---|
| **Atacante** | Kali Linux |
| **Alvo** | Metasploitable 2 |
| **IP do Alvo** | `192.168.56.102` |
| **Rede** | Host-Only (VirtualBox) |
| **Ferramentas** | Medusa v2.3, Hydra v9.7, Nmap 7.99, enum4linux, smbclient |

---

## 🔍 1. Reconhecimento e Enumeração

```bash
ping -c 3 192.168.56.102
nmap -sv --top-ports=1000 192.168.56.102
