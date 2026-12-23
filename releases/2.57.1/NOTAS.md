# NewOS 2.57.1


- **Windows ou Linux em cada VM, já na instalação do node_exporter.** Em host
  Proxmox, o `instalar-node-exporter.sh instalar --configure` agora inclui o
  coletor que publica `pve_vm_os_info` (sistema de cada VM, pelo tipo escolhido na
  configuração do Proxmox). Só leitura, a cada 5 minutos, sem token e sem agente.
  Um host já cobre o cluster inteiro. Onde o coletor avulso
  (`instalar-vm-os.sh`) já estava instalado, ele só é atualizado. O `status`
  mostra quantas VMs são Windows e Linux, e o `remover` tira o coletor.
- **node_exporter com outra pasta de textfile.** Se o serviço já lia uma pasta
  própria, os coletores passam a gravar nela; antes gravavam na pasta padrão e as
  métricas não apareciam.
