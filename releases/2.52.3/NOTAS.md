# NewOS 2.52.3


- **Logs: evento grande do Windows não vira mais várias "fontes" do mesmo IP.**
  Um evento maior que o limite de uma mensagem (como o 4104 do PowerShell,
  com o código inteiro de um módulo) era picado pelo receptor TCP; cada
  pedaço chegava sem cabeçalho e virava um host com o nome reverso do IP
  (`...lightspeed.sbcglobal.net`), o nome do `/etc/hosts` (`W2k19-...`), o
  IP ou a primeira palavra do pedaço (`function`). Agora a mensagem vai até
  256 KB inteira e, pelo TCP, pedaço sem a prioridade do syslog (`<N>`) é
  descartado. As fontes fantasmas que já existem podem ser removidas na
  lista de fontes.
- **Windows Server (coletor 1.1): sem enxurrada no log do PowerShell.** O
  coletor do `instalar-windows-exporter.ps1` usava comandos (firewall,
  conexões TCP, Defender, SMB) que carregam módulos do Windows; com o
  registro de blocos de script ligado, o código inteiro desses módulos ia
  para o log (evento 4104) a cada 2 minutos. Agora ele consulta o CIM do
  Windows direto: mesmos dados, sem carregar módulo e com menos CPU.
  Versões e regras de firewall (60/30 min), usuários e postura (30 min) e
  antivírus (10 min) rodam menos vezes; sessões, conexões, logons, IIS e
  processos continuam a cada 2 min. Para atualizar, rode de novo o comando
  de instalação em cada Windows.
