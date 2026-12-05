# NewOS 2.40.0


- Wazuh: **senha de cadastro dos agentes** vinda do NewOS Manager (1.43+).
  O Manager manda a senha no sinal só quando a deste servidor é diferente
  (o NewOS informa apenas a impressão, sha256 curto). Ela fica em
  `/etc/newos/wazuh-enroll.pass` (0600) e, com o agente instalado, em
  `/var/ossec/etc/authd.pass` (root:wazuh 0640). O agente já cadastrado
  segue conectado: a senha só é usada num recadastro, então nada reinicia.
- A instalação do agente (painel, cofre ou Manager) passa
  `WAZUH_REGISTRATION_PASSWORD` quando há senha, sem mostrá-la no log.
- Agente padrão agora 4.14.11 (versão do manager da NewFront). Quem estava
  com `WAZUH_AGENT_VERSION="4.14.7-1"` no `newos.conf` passa para 4.14.11;
  o agente instalado não muda sozinho.
- `instalar-node-exporter.sh`: cria o grupo `node_exporter` quando o `useradd`
  não cria (SUSE/SLES: "install: invalid group 'node_exporter'").
- `instalar-rsyslog.sh`: a fila em disco do encaminhamento diz a pasta
  (`queue.spoolDirectory`); no SUSE não há `$WorkDirectory` e a fila caía
  para só memória ("error creating disk queue").
