# NewOS 2.52.0


- **Prometheus: monitorar Windows Server (2019 ou mais novo).** Na visão
  geral do Prometheus, o cartão **Windows Server** traz um comando de
  PowerShell (rodar como Administrador) que baixa do NewOS o instalador
  `instalar-windows-exporter.ps1`. O servidor Windows não precisa de
  internet, só de alcançar o NewOS. O instalador coloca o
  **windows_exporter oficial** (prometheus-community) na porta 9182. O
  NewOS guarda a versão estável mais nova do `.msi` e confere o sha256,
  e o link `/dl/pacote/windows_exporter/amd64` entrega sempre essa versão.
  Ele também libera a 9182 no firewall do Windows **só para o NewOS**,
  liga a auditoria de logon (sucesso e falha) e o aumento do log de
  Segurança para 512 MB (`-SemAuditoria` deixa como está) e instala o
  **coletor de segurança NewOS** (tarefa a cada 2 min, como SYSTEM). O
  coletor publica:
  - quem está conectado e de onde (sessões RDP/console com IP e máquina
    de origem);
  - conexões por serviço e por IP (RDP, IIS, SMB, WinRM, SQL…);
  - **falhas e sucessos de logon por IP, tipo e usuário** (últimos 15 min);
  - RDP autenticado e eventos sensíveis em 24 h (usuário criado ou posto em
    grupo, conta bloqueada, serviço/tarefa instalados, log apagado);
  - **ataques no log do IIS** (SQL injection, `../`, `.env`, wp-login,
    cmd.exe…), 401/403 e quem mais pede;
  - Defender (cada proteção, assinaturas, ameaças em 7 dias) e outros
    antivírus/EDR/Wazuh;
  - firewall (perfis, regras ativas, **regras que liberam RDP/SMB/WinRM/SQL
    para qualquer IP**);
  - postura (SMBv1, NLA, TLS 1.0, convidado, administrador padrão,
    LLMNR…);
  - atualizações pendentes, a última instalada e se há reinício pendente;
  - usuários locais e administradores;
  - processos que mais consomem CPU e memória;
  - portas abertas;
  - versões de tudo (Windows, .NET, IIS, SQL Server, programas instalados).

  Junto com a coleta de CPU, memória, discos, banda por interface, serviços
  e Windows Update, isso aparece na nova dashboard **NewOS · Windows Server**,
  no mesmo visual da de hosts. O botão Grafana do host gera a dashboard já
  presa àquele servidor. Também entram o job padrão `windows` (9182), o
  **tipo do job** (node_exporter, windows_exporter ou outro) e o botão
  **Testar windows** no host. Há ainda **21 alertas** novos: servidor fora,
  força bruta por IP, logon com sucesso vindo da internet, RDP da internet,
  IIS sob ataque, log de Segurança apagado, Defender desligado ou com
  ameaça, firewall desligado, sem atualizar há 45 dias, disco, CPU, memória
  e coletor parado. Sem internet no servidor: `baixar` numa máquina com
  internet e `offline` no servidor.
