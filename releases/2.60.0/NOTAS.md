# NewOS 2.60.0


- **Automações com visual novo.** O Diagnóstico Proxmox abre com os números no topo, uma
  barra por cluster e filtro do que pede atenção, com a causa de cada item. Uso de CPU,
  memória e storage aparece em barra.
- **Snapshots agendados em passos**, com as VMs em cartões (ligada, desligada, container),
  atalhos de horário, resumo antes de agendar e contagem do que deu certo na semana.
- **Conexões em cartões**, com os comandos do Proxmox numerados e botão Copiar.
- **Segurança: bibliotecas do painel atualizadas** (FastAPI, Starlette e python-multipart).
  As antigas tinham falhas publicadas em que um pedido montado de propósito, vindo da rede
  local, podia travar o painel. O servidor precisa de internet durante a atualização para
  recebê-las; sem internet o painel atualiza e continua com as antigas.
- **Login:** a senha certa sozinha não zera mais a conta de erros. Com duas etapas, ela só
  zera depois do código certo.
