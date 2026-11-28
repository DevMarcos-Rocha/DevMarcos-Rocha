# 👋 Olá, eu sou o Marcos Felipe!

**Infraestrutura & Back-end Python** · IA Generativa · Cloud · DevOps

## 💻 Sobre mim
Trabalho na **[Vuca Solution](https://www.vucasolution.com.br)**, empresa de software para gestão de restaurantes e bares (PDV, delivery, KDS, fiscal e financeiro). Lá eu desenvolvo ferramentas internas de monitoramento, integração e apoio à implantação de clientes.

Tenho mais de 5 anos em TI, vindo de **suporte e infraestrutura**: redes, firewalls, Active Directory, virtualização e servidores Linux e Windows. Uso programação, principalmente **Python**, para transformar problemas reais de operação em ferramentas. Sou formado em **Gestão da Tecnologia da Informação** (Estácio) e fiz a formação de **Back-end Python** da Alura.

---

## 🚀 Na Vuca Solution

**Vuca Monitor** · monitoramento das máquinas dos clientes
- **Agente Windows em Go**, leve e com atualização automática, instalado nas máquinas que rodam o Vuca Local; em piloto com 8 máquinas.
- **API de ingestão e worker** em FastAPI, com PostgreSQL + TimescaleDB para séries temporais e contratos de dados versionados (JSON Schema).
- **Classificação automática da causa** das falhas: máquina, nuvem, rede, periférico, configuração ou aplicação, por módulo (Impressão, PDV, Balança, WhatsApp).
- **7 dashboards no Grafana**, de visão geral da base até a linha do tempo de cada máquina e o acompanhamento da migração do Vuca Print para o Vuca Local.
- **Operação:** Docker Compose, publicação pelo Cloudflare Tunnel, instalador com Inno Setup e scripts de anonimização e varredura de dados sensíveis.

**Vuca PDV Sync** · integração iFood ↔ PDV
- **Auditoria do cardápio do iFood (XLSX)** linha a linha, com 8 estados de diagnóstico e código automático só com correspondência única e comprovada.
- **Patch mínimo da planilha:** só a coluna do Código PDV muda, e o arquivo é verificado antes da entrega.
- **Integração do zero:** monta o Cardápio iFood e cadastra no Estoque o que falta, com prévia, confirmação e envio em lotes.
- **Segurança:** a senha da retaguarda fica só na memória durante a coleta; a coleta é só de leitura, e mudanças de layout da retaguarda bloqueiam a gravação.
- **Qualidade:** Python 3.13, FastAPI, SQLAlchemy + Alembic, mypy strict, testes automatizados e CI no GitHub Actions.

---

## 🧪 Outros projetos

**Zenith AI PRO** · sistema operacional pessoal assistido por IA
- Você fala em linguagem natural e a IA **age**: atualiza as páginas de finanças, tarefas e metas e confirma o que fez.
- Python, FastAPI e Google Gemini, auto-hospedado.

**Service Desk com IA** · automação de documentação
- Aplicação em Python integrada ao Google Gemini que transforma requisições não estruturadas em documentação técnica padronizada (ITIL), reduzindo bastante o tempo de documentação do suporte.

**HomeLab HA** · laboratório SRE
- Cluster Proxmox VE em alta disponibilidade: redes virtuais, storage segregado, containers LXC, firewall pfSense e testes de falha com Live Migration. Hoje hospeda a produção do Vuca Monitor.

**PS Infra-Toolkit** · automação em PowerShell
- Scripts para Active Directory, diagnóstico de rede e manutenção de estações e servidores Windows.

> Os repositórios são privados. Se quiser ver o código, me chame no LinkedIn que eu libero o acesso.

---

## 🧭 Práticas de Engenharia
- Diagnóstico de causa raiz com dados reais antes de corrigir.
- Ferramentas seguras para quem opera: prévia, confirmação e nada gravado sem conferência.
- Tipagem estrita, testes automatizados e CI.
- Dados sensíveis fora do código e dos logs, com anonimização.
- Documentação técnica para a equipe e para a diretoria (briefings, guias e apresentações).
- Desenvolvimento assistido por IA com **Claude Code**.

---

## 🛠️ Tecnologias e Ferramentas

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/TimescaleDB-FDB515?style=for-the-badge&logo=timescale&logoColor=black" alt="TimescaleDB" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />

  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code" />

  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Proxmox_VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white" alt="Proxmox VE" />
  <img src="https://img.shields.io/badge/pfSense-212121?style=for-the-badge&logo=pfsense&logoColor=white" alt="pfSense" />

  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server" />
  <img src="https://img.shields.io/badge/Active_Directory-0078D4?style=for-the-badge" alt="Active Directory" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

---

## 📌 Infraestrutura
- **Redes e segurança:** firewalls (pfSense, Fortigate), VLANs, NAT, VPN corporativa e roteamento de borda.
- **Servidores:** Windows Server 2019, Active Directory e GPOs, Linux e GLPI.
- **Virtualização e cloud:** Proxmox VE em HA, LXC e Docker, migração de dados para a nuvem com Rclone e Microsoft 365.

---

## 📫 Onde me encontrar

<p align="left">
  <a href="https://www.linkedin.com/in/marcos-felipe-ti/">
    <img src="https://img.shields.io/badge/LinkedIn-marcos--felipe--ti-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

---

## 📊 Stats

<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=DevMarcos-Rocha&show_icons=true&include_all_commits=true&hide_border=true&theme=bear&locale=pt-br" height="160" alt="Estatísticas do GitHub" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs?username=DevMarcos-Rocha&layout=compact&langs_count=6&hide_border=true&theme=bear&locale=pt-br" height="160" alt="Linguagens mais usadas" />
</p>
