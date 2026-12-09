# NewOS 2.44.0


- **Backup Hyper-V: restauração mais rápida e acompanhada.** O NewOS monta o
  VHDX dinâmico direto do backup (só os blocos com dado), sem a conversão
  pelo qemu-img; um disco de 20 GiB com 1,2 GiB de dado vira um VHDX de
  1,3 GiB. A tela mostra a fase ("conferindo os incrementais", "gerando o
  VHDX", "copiando para o Hyper-V", "registrando a VM"), o disco, a
  porcentagem, quanto já foi e a velocidade. Na restauração no lugar, a VM só
  é desligada depois da cópia, na hora de trocar os discos.
- **Limite de banda (MB/s)** opcional por job de backup e por restauração.
- **Cancelar a restauração.** O host para no próximo bloco e apaga o que
  ficou pela metade (arquivos `.newos-parcial`/`.newos-tmp` e a pasta da VM
  nova ainda não registrada); a troca de discos da VM nunca é interrompida no
  meio. Em erro, a limpeza é a mesma e a mensagem diz o passo.
- **Backup Hyper-V: "disco em uso" (0x80070020) no .avhdx.** Corrigido o
  checkpoint de backup que ficava na VM quando ela também tinha checkpoint
  padrão (o Windows devolvia o checkpoint duas vezes e a exclusão falhava);
  o backup espera a fusão de discos do Hyper-V terminar antes de começar,
  tenta montar o disco de novo e, se o Windows não deixar, lê a cadeia
  VHDX/AVHDX direto, sem montar. O erro, quando sobra, explica as causas
  (fusão em andamento, checkpoint antigo, outro programa de backup,
  antivírus) e o que fazer. O aviso de checkpoint padrão diz quantos e de
  quando é o mais antigo. Uma VM com erro não derruba as outras do job; o
  aviso diz "com erro em N de M VM(s)".
- **Instalação de pacotes mais robusta (todos os módulos).** Se outra
  instalação estiver rodando (atualização automática do Debian), o NewOS
  espera e avisa ("Aguardando outra instalação terminar: ..."); termina uma
  instalação interrompida (`dpkg --configure -a`), atualiza a lista de
  pacotes vencida e tenta de novo com `apt-get -f install`. O erro final traz
  o motivo real do apt. Era o caso do Acesso remoto que só ativava depois de
  reiniciar.
- **Logs (Graylog): tag por fonte.** Em "Quem está mandando", cada fonte pode
  ganhar uma tag (letras, números, `.`, `_`, `-`; até 64), pelo nome (syslog)
  ou pelo IP inteiro; o nome vale sobre o IP. As mensagens dessa fonte chegam
  ao Graylog com o campo `newos_tag` além do `newos` — bom para separar
  clientes num Stream. Sem tag, nada muda. Manual com o exemplo de Stream.
