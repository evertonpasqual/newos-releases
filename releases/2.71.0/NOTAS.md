# NewOS 2.71.0


- **Revisão semanal dos clusters (Automações › Revisão semanal):** uma vez por semana o NewOS confere o Proxmox e lista as VMs
  fora da rotina de backup, as que estão na rotina mas sem cópia boa há mais de 7 dias, os discos marcados para não entrar no
  backup, os snapshots com mais de 7 dias e os storages quase cheios. Também mostra, sem contar como pendência, discos soltos e
  VMs desligadas há muito tempo.
- Vem ligada, no domingo às 22:00. O dia, o horário e os dois prazos mudam na tela, e **Revisar agora** roda na hora.
- **Só lê:** quem exclui o snapshot ou põe a VM no backup é você. Pela lista dá para marcar os snapshots e agendar a exclusão, ou
  deixar um item como está, com o motivo e por quanto tempo.
- O resultado vai para o NewOS Manager (1.93) e, se as notificações estiverem ligadas, para o e-mail e o Telegram: um aviso por
  revisão, só quando há o que fazer, e um OK quando tudo foi resolvido.
- O que não deu para conferir (servidor parado, storage sem resposta, permissão faltando) aparece dito, em vez de sumir da lista.
