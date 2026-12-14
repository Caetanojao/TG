# TG — Hyper-V, NetBox & Zabbix Automation

Automação de inventário e monitoramento de máquinas virtuais Hyper-V utilizando **PowerShell, NetBox, Zabbix e Docker**.

O projeto tem como objetivo automatizar o processo de registro de máquinas virtuais no NetBox e sua integração com o Zabbix, reduzindo atividades manuais, padronizando o inventário de infraestrutura e facilitando a configuração do monitoramento.

---

## Arquitetura

A solução utiliza três componentes principais:

- **Hyper-V:** ambiente de virtualização onde as máquinas virtuais são provisionadas.
- **NetBox:** centraliza o inventário e as informações de infraestrutura.
- **Zabbix:** realiza o monitoramento das máquinas virtuais.

A comunicação entre os componentes é realizada por meio de scripts PowerShell, APIs REST e do plugin `nbxsync`.

```mermaid
flowchart TD
    A[Hyper-V Host] --> B[PowerShell Script]
    B -->|Inventário via API REST| C[NetBox]
    C -->|nbxSync| D[Zabbix]
    D --> E[Monitoring]
    
    subgraph Linux VM - Docker
        C
        D
        F[(PostgreSQL)]
        G[(Redis)]
    end
    
    C --> F
    C --> G
    D --> F
```

## Fluxo de automação

1. **Coleta de informações:** o script PowerShell consulta as máquinas virtuais do Hyper-V e coleta informações como nome, CPU, memória, endereço IP, MAC Address e armazenamento.
2. **Integração com NetBox:** os dados coletados são enviados por meio da API REST para registrar ou atualizar os objetos correspondentes no inventário.
3. **Sincronização com Zabbix:** o plugin `nbxsync` realiza a integração entre NetBox e Zabbix, permitindo associar templates e grupos de hosts.
4. **Monitoramento:** após a sincronização, os hosts ficam disponíveis no Zabbix para monitoramento.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| PowerShell | Automação e coleta de informações do Hyper-V |
| Hyper-V | Virtualização |
| NetBox | Gerenciamento de inventário |
| Zabbix | Monitoramento de infraestrutura |
| nbxsync | Integração NetBox e Zabbix |
| Docker Compose | Orquestração dos containers |
| PostgreSQL | Banco de dados |
| Redis | Filas e processamento do NetBox |
| Python | Dependências e integração do plugin |

## Estrutura do projeto

```text
TG/
│
├── netbox/
│   └── plugins.py
│
├── script-powershell/
│   └── Scripts de automação
│
├── Dockerfile-Plugins
├── plugin_requirements.txt
├── docker-compose.yml
├── docker-compose.override.yml
│
└── README.md
```

## Ambiente Docker

O ambiente Linux utiliza Docker Compose para executar os serviços necessários.

### Containers

| Container | Serviço |
|---|---|
| netbox | Aplicação NetBox |
| netbox-worker | Processamento de tarefas em background |
| netbox-housekeeping | Rotinas de manutenção do NetBox |
| netbox-postgres | Banco de dados do NetBox |
| netbox-redis | Serviço Redis |
| zabbix-server | Servidor de monitoramento |
| zabbix-web | Interface web do Zabbix |
| zabbix-db | Banco de dados do Zabbix |

### Portas utilizadas

| Serviço | Porta |
|---|---|
| NetBox | 8000 |
| Zabbix Web | 8080 |
| Zabbix Server | 10051 |

## Instalação e inicialização

### Pré-requisitos

- Host com Hyper-V configurado.
- Máquina virtual Linux com Docker e Docker Compose.
- Acesso à API REST do NetBox.
- Configuração de acesso à API do Zabbix.

### 1. Clonar o repositório

```bash
git clone https://github.com/Caetanojao/TG.git

cd TG
```

### 2. Configurar as integrações

Antes de iniciar o ambiente, configure os parâmetros de conexão e autenticação:

- NetBox: endereço da API e token de acesso.
- Zabbix: endereço do servidor e credenciais de integração.
- PowerShell: endereço do NetBox e token da API.

**Importante:** utilize variáveis de ambiente ou arquivos de configuração locais para armazenar credenciais. Não versione senhas, tokens ou chaves secretas no Git.

### 3. Construir e iniciar os containers

```bash
docker compose up -d --build
```

### 4. Verificar os containers

```bash
docker compose ps
```

### 5. Consultar os logs

```bash
docker compose logs -f
```

### 6. Derrubar o ambiente

```bash
docker compose down
```

Para remover também os volumes persistentes, utilize:

```bash
docker compose down -v
```

**Atenção:** o último comando remove os volumes de dados e pode apagar os bancos de dados do ambiente.

## Integração NetBox e Zabbix

A integração é realizada utilizando o plugin [nbxsync](https://github.com/netbox-community/nbxsync).

O plugin é instalado durante a construção da imagem personalizada do NetBox, por meio do arquivo `Dockerfile-Plugins` e das dependências definidas em `plugin_requirements.txt`.

A configuração do plugin é realizada em:

```text
netbox/plugins.py
```

Essa configuração define os parâmetros de comunicação com o Zabbix, permitindo que o NetBox seja utilizado como ponto central para a sincronização do inventário e das informações de monitoramento.

## Objetivos do projeto

- Automatizar o cadastro de máquinas virtuais no inventário.
- Reduzir atividades manuais de configuração.
- Centralizar informações de infraestrutura.
- Integrar inventário e monitoramento.
- Padronizar o provisionamento de hosts.
- Facilitar a expansão para outros ambientes de virtualização.

## Possíveis evoluções

- Integração com VMware e Proxmox.
- Execução automatizada e recorrente dos scripts.
- Implementação de webhooks para sincronização de eventos.
- Expansão da automação com Ansible.
- Implementação de descoberta automática de infraestrutura.
- Melhorias no tratamento de erros e logs.

---

**Projeto:** TG — Hyper-V, NetBox & Zabbix Automation  
**Repositório:** [github.com/Caetanojao/TG](https://github.com/Caetanojao/TG)
