# NewOS 2.58.0


- **Automações › Snapshots agendados.** Escolha a VM (ou container), o dia e a hora
  para **criar** ou **excluir** um snapshot no Proxmox. Na criação dá para marcar a
  exclusão automática em outra data e guardar também a memória da VM.
- **Confirmação de verdade:** o NewOS espera a tarefa terminar e confere na lista de
  snapshots da VM. O resultado fica no histórico da tela; se falhar sai aviso por
  e-mail, e o e-mail de sucesso é opcional em cada agendamento.
- **Cuidados:** VM travada por backup ou Proxmox fora do ar, tenta de novo por 30
  minutos. Se o NewOS estava desligado no horário, não executa depois de 1 hora. Na
  exclusão, confere se é o mesmo snapshot que foi escolhido.
- **Mesmo token, sem ser administrador:** a tela Conexões traz os comandos que somam
  ao usuário só a permissão de snapshot (`VM.Snapshot`). O diagnóstico continua
  apenas lendo.
- **Prometheus › dashboards novos de Host e Ceph** para o Grafana: tela executiva por
  host (o que fazer agora, temperatura, tráfego, partições e quem está consumindo) e
  Ceph com um disco por OSD, pools e PGs. Valem para os modelos e para os botões
  Grafana de cada host, cluster e Ceph; quem já importou precisa importar de novo.
