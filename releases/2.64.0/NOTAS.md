# NewOS 2.64.0


- **Automações › Teste de restauração**: a prova de que o backup volta. O NewOS sorteia uma VM do cluster (quem nunca
  foi testada vem antes), restaura o backup mais novo com outro ID, liga, espera alguns minutos, tira o **print da tela**,
  pergunta ao sistema se ele respondeu e apaga a VM de teste. O resultado traz a duração, o tamanho, a data do backup e o
  print, e avisa por e-mail e Telegram. Dá para testar na hora, marcar data ou ligar uma **rotina** por cluster (mensal
  ou semanal).
- **A VM do cliente não é tocada, e a de teste não fala com ninguém**: ela já nasce com todas as placas de rede
  desconectadas, e o NewOS relê a configuração antes de ligar. Se alguma placa continuar ligada, se um disco não for dela
  ou se ela usar placa ou USB do host, não liga. Só é apagada a VM com a marca do teste. NewOS reiniciado no meio, Proxmox
  fora do ar ou módulo desligado: ele retoma e termina a limpeza.
- **Servidor que demora a ligar**: se a VM tem o agente e ele ainda não respondeu, ou se a tela está apagada, o NewOS
  espera mais 2 minutos, até duas vezes, e tira outro print. Se nem assim responder, o resultado diz isso.
- **Quando a restauração falha**, o resultado conta o motivo que está no registro do Proxmox (por exemplo, um pedaço do
  backup que falta no PBS), em vez do comando que falhou. Serviço reiniciado, nó que caiu, PBS
  fora do ar ou storage cheio no meio não reprova o backup: o teste aparece como não feito.
- **Parar um teste** espera o Proxmox terminar de restaurar e apaga a cópia sem ligar: matar a tarefa deixaria uma VM
  travada e um disco solto. Se isso acontecer por fora, o NewOS diz qual VM ficou e o comando para apagar.
- **Cuidado com o cluster**: não começa com backup rodando ou prestes a começar, exige 10% livre no storage com a VM
  restaurada e memória livre no nó, limita a memória da VM de teste a 8 GB e pula as maiores que o limite (200 GB, ajustável).
- **Permissão pequena**: a VM de teste nasce num pool próprio, e o papel que cria e apaga VM vale só nele. Comandos prontos
  em **Conexões**. Para o print, a conexão aceita a senha do usuário (o Proxmox não deixa o token abrir console): fica
  cifrada, nunca volta para a tela, e o NewOS só abre o console da VM que ele mesmo criou. Sem a senha, o teste roda sem print.
- **Diagnóstico**: "Restore realizado" e a data passam a ser respondidos também por estes testes.
- Módulo Automações desligado no meio de um upgrade ou teste: o que já começou termina, em vez de ficar pela metade.
