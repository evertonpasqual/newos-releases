# NewOS 2.61.0


- **Upgrade de VM com hora marcada** (Automações › Upgrade e energia). Escolha a VM, a CPU e
  a memória novas e o horário: o NewOS desliga a VM, aplica, liga, confere e avisa no
  Telegram, com a mudança e quanto tempo ela ficou fora do ar. Também liga e desliga VM.
- **VM que não desliga em 10 minutos** leva hard stop, e o aviso diz isso. Dá para desmarcar
  em cada agendamento.
- **Se a VM não ligar com o tamanho novo**, o NewOS volta ao antigo, liga e conta o motivo.
  Se ele reiniciar ou perder o Proxmox no meio, retoma de onde parou.
- **Snapshots esquecidos:** procura no cluster os que têm mais de 7 dias; você marca quais
  saem e quando.
- O Proxmox precisa liberar um papel a mais, só para ligar, desligar e mudar CPU e memória
  (comando em Automações › Conexões).
