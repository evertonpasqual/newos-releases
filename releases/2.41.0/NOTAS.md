# NewOS 2.41.0


- Módulo novo **Backup Hyper-V** (Sistema › Módulos): backup das VMs de hosts
  Hyper-V (Windows Server 2016 ou mais novo) para uma pasta deste NewOS
  (disco de dados ou pasta remota do NShare).
  - **Hosts**: IP/nome, WinRM 5985 (NTLM, cifrado pelo próprio NTLM) ou 5986
    (HTTPS), usuário e senha do Windows (cifrada, nunca volta para a tela nem
    para o log). Testar lista as VMs (estado, geração, discos, tamanho).
    Nada é instalado no Windows: o agente PowerShell vai a cada execução.
  - **Jobs**: VMs, pasta, dias e horário, número de pontos, consistência.
    Cada VM fica em um job só. Rodar agora, cancelar, andamento ao vivo
    (VM, % e bytes), histórico com tamanho, duração, velocidade e motivo do
    erro, log por execução, conferir os backups (SHA-256).
  - **Completo e depois só o que mudou (RCT)**: checkpoint de recuperação
    de produção (VSS; se o convidado recusar, consistente a falhas com aviso,
    ou erro se o job exigir produção), leitura do VHDX parado montado
    somente leitura, blocos zerados de fora; nas seguintes, só os blocos
    alterados (`GetVirtualDiskChanges` desde o ponto de referência anterior),
    depois o checkpoint vira ponto de referência. Referência perdida, disco
    redimensionado ou restaurado no lugar: completo de novo, com o motivo.
  - **Verificação**: o host calcula o SHA-256 do que lê; o NewOS confere tudo
    que chegou antes de aceitar o ponto (se não confere, descarta e o ponto
    de referência anterior continua valendo).
  - **Retenção sem novo completo**: cada disco é uma base (`.raw` esparso) +
    incrementais (`.dat` + mapa); acima de N pontos, o incremental mais
    antigo é fundido na base (refeito sozinho se a energia cair no meio).
  - **Restauração**: VM inteira como cópia nova (placas de rede
    desconectadas, a não ser que marque), VM inteira no lugar (desliga, troca
    os discos e guarda os anteriores como `.antes-<data>`), ou um disco só
    entregue numa pasta do host. O NewOS monta base + incrementais e converte
    para VHDX (qemu-img); o Hyper-V copia.
  - **Segurança**: o Hyper-V grava num compartilhamento oculto do Samba do
    NewOS (conta própria `hvbackup`, senha aleatória, só os IPs dos hosts
    cadastrados) que aponta só para a área de troca; os backups ficam numa
    pasta só do root, que o Windows não alcança (um host comprometido não
    apaga os backups).
  - Avisos por e-mail na categoria nova **Backup Hyper-V** (falha, aviso e,
    no modo todas, concluído); métrica `newos_hyperv_job_ok` no node_exporter;
    configuração e senhas entram no backup do sistema; a desativação pelo
    Manager apaga as senhas e a suspensão para a agenda.
- NShare: outros módulos podem acrescentar compartilhamentos próprios
  (`/etc/newos/smb.d/<modulo>.conf`, incluídos no `smb.conf`) e IPs que
  chegam na 445 (`<modulo>.allow`); o NShare continua sendo o único a gerar
  o `smb.conf` e a proteção da porta.
- NShare: a proteção das portas 445/2049 não falha mais quando um IP ou rede
  autorizada está dentro de outra (o nft recusava faixas sobrepostas).
- Pipeline: etapa nova 28/29 com um Hyper-V simulado que grava pelo Samba de
  verdade (completo, RCT, retenção, restauração bit a bit, bit trocado no
  caminho, VSS recusado, queda, RCT perdido, cancelamento, agenda).
