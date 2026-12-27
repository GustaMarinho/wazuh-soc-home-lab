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
