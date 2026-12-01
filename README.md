# 🔐 Desafio DIO Santander - Cyber Security

## 📌 Descrição do Projeto

Este repositório documenta a execução de um laboratório prático de **testes de intrusão controlados** (ethical hacking), simulando ataques de força bruta e password spraying contra ambientes vulneráveis, utilizando o **Kali Linux** e a ferramenta **Medusa**, além do **Hydra** e **enum4linux** para enumeração e validação.

O objetivo é demonstrar, na prática, como credenciais fracas podem ser exploradas em serviços como **FTP**, **HTTP (DVWA)** e **SMB**, e quais medidas de mitigação devem ser aplicadas para proteger esses ambientes.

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

## 🔍 1. Reconhecimento e Enumeração de Serviços

Inicialmente, validamos a conectividade e realizamos o scan de portas e serviços do alvo.

### 1.1 Teste de conectividade (ping)

```bash
ping -c 3 192.168.56.102
