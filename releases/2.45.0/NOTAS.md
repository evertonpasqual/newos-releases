# NewOS 2.45.0


- **Módulo Varredura de vulnerabilidades (OpenVAS)**: o motor da Greenbone
  Community Edition em containers (só o motor, sem a tela web dela), numa
  fatia própria com teto de memória e CPU. Só liga com a **autorização do
  cliente** registrada (quem, quando, referência, validade e as redes que
  podem ser varridas); sem 4 vCPU, 8 GB, 60 GB livres e o módulo Docker,
  não liga e mostra o que falta.
- **Agendamento** combinado com o cliente: uma vez, semanal ou mensal, com
  janela máxima (passou, para sozinha e guarda o que achou), exclusões,
  intensidade leve ou normal e "Rodar agora". Alvo fora das redes
  autorizadas é recusado; revogar a autorização para a varredura e desliga
  os agendamentos.
- **Resultados** por varredura e por máquina, com a correção sugerida e os
  CVE; assinaturas atualizadas toda semana.
- O que for de nível médio para cima vai ao NewOS Manager 1.51 (Análise de
  segurança › OpenVAS, por cliente).
- Módulos podem pedir uma tela antes de ligar (`enable_url` no manifesto).
- Validado numa varredura real: o scanner roda sem a trava
  `no-new-privileges` do Docker (sem ela não acha as máquinas ligadas); um
  intermediário entre o gvmd e o scanner contorna o bug da Greenbone em que
  o gvmd só espera 32 s pela lista de testes (com ~200 mil testes o scanner
  leva uns 17 min; a lista fica guardada por versão do feed); teto de
  memória de 75% da RAM; o preparo espera até 24 h pelas assinaturas.
- **Logs**: mensagem de até 64 KB chega inteira (antes, 8 KB). Evento longo
  do Windows (script do PowerShell, por exemplo) chegava picado e cada
  pedaço aparecia como um host novo com nome estranho ("sent",
  "contains"...). Acima de 64 KB o resto é descartado, sem virar outra
  mensagem.
- **Logs › Como mandar os logs**: FortiGate com `set format rfc5424` (aparece
  com o nome dele, e não "date=...") e `set mode reliable` (TCP) quando o
  TCP está ligado; MikroTik define o `/system identity` e usa bsd-syslog (o
  nome vem no cabeçalho); Windows já junta as linhas do evento numa só.
- **Servidor › /etc/hosts**: ao recarregar a página, o navegador preenchia
  todas as linhas com o último IP digitado (o arquivo estava certo, só a
  tela mostrava errado e, se salvasse de novo, gravaria o IP errado).
