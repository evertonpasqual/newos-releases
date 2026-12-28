# NewOS 2.63.0


- **Senha e criptografia nos hosts do Prometheus**: até aqui, quem alcançava a porta 9100 de um host
  lia todas as métricas dele. Agora o host só responde com a senha deste NewOS, e por HTTPS. Nos hosts
  que já existem, rode `bash instalar-node-exporter.sh proteger`; nos novos, a opção `--proteger` já
  vem no comando da tela. Vale para o node_exporter e para o zfs_exporter.
- Não há senha para digitar nem guardar: o NewOS cria a dele, o script leva só o hash, e a coleta troca
  sozinha em até 1 minuto, sem perder o histórico. Em Alvos, o cadeado mostra quem já está protegido.
- O certificado de cada host fica registrado. Se mudar, a coleta para e a tela pede a conferência; o
  NewOS nunca aceita outro sozinho. Dois NewOS podem ler o mesmo host, cada um com a sua senha.
- **Automações**: a permissão dada no Proxmox aparece sozinha no NewOS e no Manager em alguns minutos,
  sem clicar em Testar.
- **Correção**: num NewOS desativado e reativado, ligar o Prometheus de novo falhava por falta da
  configuração do SNMP.
