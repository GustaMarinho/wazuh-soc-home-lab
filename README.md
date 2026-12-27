# WAZUH SOC HOME LAB

## Objetivo


Implantar um ambiente de monitoramento de segurança com o SIEM Wazuh, integrando endpoints Linux e Windows, para detectar ataques simulados em laboratório (como força bruta de SSH, alteração de arquivos críticos e falhas de logon no Windows). O projeto inclui a criação de regras customizadas, resposta ativa, mapeamento dos eventos para o MITRE ATT&CK e um relatório de incidente, demonstrando na prática o fluxo de trabalho de um analista SOC N1.


### Habilidades desenvolvidas 

- Operação de SIEM (Wazuh): agentes, regras, dashboards e resposta ativa
- Análise de logs e investigação de incidentes em Linux e Windows
- Detecção de ameaças com MITRE ATT&CK e criação de regras customizadas
- Hardening, gestão de vulnerabilidades e troubleshooting
- Documentação técnica e relatório de incidente (README, diagramas e Git)


### Ferramentas usadas

- Virtual box
- Wazuh
- Linux Mint
- Ubuntu server
- Windows 7
- Kali linux


## Passos

### Instalar as VMs

  Para começar o projeto, é preciso instalar todas as VMs necessárias para simular um ambiente real. Foi utilizado o ubuntu server para instalar o Wazuh server. o windows 7 e o linux mint serão utilizados para instalar o wazuh agent para coletar e encaminhar informações e o kali linux para executar os ataques (foi usado o windows 7 para esse lab, respeitando os limites da máquina utilizada)


<img width="561" height="51" alt="KALI LINUX" src="https://github.com/user-attachments/assets/1d08194b-442a-4e2e-969f-c2fcaa03b9b7" />
<img width="577" height="57" alt="LINUX MINT" src="https://github.com/user-attachments/assets/314c7159-7a6a-473c-8c6c-ee03cac327f1" />
<img width="573" height="55" alt="UBUNTU SERVER" src="https://github.com/user-attachments/assets/637c1d38-7188-4adf-8084-db16fe236953" />
<img width="578" height="58" alt="WINDOWS 7" src="https://github.com/user-attachments/assets/7589e6d9-35a2-4972-829b-b825108efa48" />
