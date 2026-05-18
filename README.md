![Banner Dark Tech](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExMWhvbnJ1ZWE2aXFpdnZqeGNzOHZxeXpsdGhoajN0OWxraHI2bWFydCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/utx4rJxu0MiGc/giphy.gif)

# 🎭 BLCK_PHISH | Credential Harvester Lab

<p align="center">
  <img src="https://img.shields.io/badge/Vetor-Engenharia_Social-orange?style=for-the-badge&logo=target" alt="Security">
  <img src="https://img.shields.io/badge/Tool-SEToolkit-red?style=for-the-badge" alt="Tool">
  <img src="https://img.shields.io/badge/Status-Educational_Only-blue?style=for-the-badge" alt="Status">
</p>

---

## ⚡ SOBRE O PROJETO
Este laboratório demonstra a execução técnica de um ataque de **Phishing** via **Credential Harvester** (Colheita de Credenciais). Utilizando o **Social-Engineer Toolkit (SET)**, simulamos a clonagem de uma interface de rede social para interceptar requisições `POST` contendo credenciais de utilizadores.

> **Nota:** Este projeto é para fins estritamente didáticos, realizado como parte do desafio final do Formação Cybersecurity Specialist da DIO.

---

## 🛠️ SETUP DO ARSENAL

### Requisitos
- **Sistema:** Kali Linux ou Parrot OS (preferencial).
- **Ferramenta:** SEToolkit instalado (`sudo apt install setoolkit`).
- **Rede:** Acesso root para manipulação da porta 80.

---

## ⚔️ OPERAÇÃO: PASSO A PASSO

O fluxo de ataque foi configurado seguindo os seguintes módulos do SET:

1.  **Acessar o Toolkit:**
    ```bash
    sudo setoolkit
    ```

2.  **Configurar o Vetor de Ataque:**
    - Selecionar `1) Social-Engineering Attacks`
    - Selecionar `2) Website Attack Vectors`
    - Selecionar `3) Credential Harvester Attack Method`
    - Selecionar `2) Site Cloner`

3.  **Definição do Alvo:**
    - **IP for the POST:** `[IP_DO_ATACANTE]`
    - **URL to Clone:** `https://www.facebook.com`

---

## 🕵️ ANÁLISE DOS RESULTADOS
Uma vez que a página é clonada e o servidor local é iniciado, qualquer dado inserido nos campos de formulário é interceptado e exibido no terminal do atacante.

**Exemplo de log capturado:**
```text
[!] Intercepting Credential Harvester...
[!] Possible username field found: email=blck0utsh@empresa.com
[!] Possible password field found: pass=blck0utsh@121212
