# NewOS 2.42.2


- Backup Hyper-V: o job falhava com "Access is denied" quando a pasta dos
  backups estava numa **pasta remota do NShare** (NAS por SMB, montada como
  root e 0770) ou dentro de uma pasta que outra conta não atravessa (ex.:
  `/home/<usuario>`, 0700). A conta de troca do Samba não chegava até a
  pasta de troca. Agora o compartilhamento de troca grava como root, sem
  seguir links: o Windows continua enxergando só a pasta de troca.
- Backup Hyper-V: o erro diz em que passo falhou (lendo a VM, abrindo a
  pasta de troca, criando o checkpoint, copiando os discos...) e, em "Access
  is denied" ao ler a VM, lembra que o usuário precisa ser administrador do
  host (conta local que não é o Administrador embutido:
  `LocalAccountTokenFilterPolicy=1`).
- Tela de entrada: o verso do cartão (código do MFA) não mostra mais a frente
  espelhada por cima em alguns navegadores (Safari).
- Pipeline: o teste do Backup Hyper-V cobre job numa pasta remota do NShare
  (completo, incremental e restauração bit a bit) e numa pasta fechada em
  `/home`.
