# NewOS 2.43.0


- **Wazuh: nome único do agente.** Servidores com o hostname padrão (`NewOS`,
  `localhost`, `debian`...) eram recusados pelo manager a partir do segundo
  ("Duplicate name 'NewOS', rejecting enrollment"). Agora o agente se cadastra
  com o hostname quando ele é próprio; senão com o nome do servidor no NewOS
  Manager; senão com o hostname + o começo do machine-id (ex.: `NewOS-3fa9c1`).
  Agente já instalado e recusado: "Instalar e ligar de novo" (ou o pedido do
  Manager) corrige o nome e recadastra; agente já cadastrado não muda.
  Sistema › Servidor › Segurança mostra o nome que será usado.
- Backup Hyper-V: enquanto o job roda, a tela do job e a Visão geral mostram a
  VM, o disco, o quanto já foi lido e gravado e a **velocidade da cópia**
  (MiB/s), atualizando sozinhas.
- Backup Hyper-V: **avisos explicados**. Checkpoint de produção recusado (ex.:
  erro 32770) diz o porquê (o VSS de dentro da VM não respondeu), que a cópia
  é consistente a falhas (como uma queda de energia) e o que fazer (Linux:
  `hyperv-daemons` com o `hv-vss-daemon` ligado; Ubuntu:
  `linux-cloud-tools-virtual`; Windows: serviço de integração Backup). VM com
  checkpoint de outro programa de backup (Veeam, Altaro...) explica o risco.
  Os avisos aparecem no histórico do job e no e-mail.
- NShare: com o Servidor NFS desligado, o `nfsdcld` continuava rodando e
  escrevia "pipe read failed" sem parar no syslog, até encher a `/var`
  (21 GB num dia na VM de teste). Desligar o NFS agora para o `nfsdcld`, e a
  atualização para o que tiver ficado rodando.
- **NewOS como VM do Hyper-V**: o `hyperv-daemons` (VSS, troca de dados) vem
  na ISO e é instalado na atualização quando o NewOS roda no Hyper-V, para o
  backup do próprio NewOS sair consistente. Fora do Hyper-V os serviços não
  sobem.
