# NewOS 2.54.0


- **Automações, vários clusters no mesmo cliente.** Cada Proxmox VE em
  Conexões é um cluster e sai como um ambiente separado no diagnóstico. No PBS
  você marca quais clusters ele guarda; sem marcar, o NewOS continua achando
  pelo endereço.
- **Escolha dos itens coletados, por cluster.** Em Conexões › Itens coletados,
  o que for desmarcado não é respondido pela coleta e vai para o relatório do
  cliente como fora do escopo (precisa do NewOS Manager 1.68).
- PBS fora do ar na coleta: o item diz qual PBS não respondeu, em vez de pedir
  para cadastrar.
