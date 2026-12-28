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
<img width="574" height="53" alt="LINUX MIN2" src="https://github.com/user-attachments/assets/43b8120d-a681-439b-974b-0a5821c38a52" />
<img width="573" height="55" alt="UBUNTU SERVER" src="https://github.com/user-attachments/assets/637c1d38-7188-4adf-8084-db16fe236953" />
<img width="578" height="58" alt="WINDOWS 7" src="https://github.com/user-attachments/assets/7589e6d9-35a2-4972-829b-b825108efa48" />

### Colocar todas as VMs em uma rede isolada

É necessário colocar todas as VMs em uma rede isolada para diminuir os riscos e não comprometer a rede principal. Como a rede interna no virtual box não tem DHCP, é necessário setar um Ip fixo em cada máquina para que haja comunicação.

### Instalando o Wazuh server 

O wazuh server vai ser instalado no ubuntu server. primeiro devemos atualizar o ubuntu

sudo apt update && sudo apt upgrade -y
sudo apt install curl wget unzip -y

### Instalar o assistente de instalação

Vamos seguir o que está indicado na documentação https://documentation.wazuh.com/current/quickstart.html

curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh

### Baixar os componentes 

sudo bash ./wazuh-install-5.0.0.sh -a -id
