# NewOS 2.53.0


- **Módulo Automações, com o diagnóstico do Proxmox.** Cadastre o Proxmox VE e
  o PBS em Automações › Conexões, com um usuário **só de leitura** (os
  comandos prontos estão na tela). O NewOS lê a API e responde o checklist de
  risco do cliente; no NewOS Manager 1.67 o analista pede a coleta ao gerar o
  Book e só revisa.
- Além do que já era preenchido à mão (versões, kernel, pacotes, quórum, uso,
  MFA, backup, restore), aponta o que pode virar problema: disco no fim da
  vida, storage e PBS que enchem em 90 dias, cluster que não aguenta perder um
  nó, kernel instalado sem reiniciar, VM ligada sem backup, snapshot
  esquecido, certificado vencendo, serviço parado e relógio fora de hora.
- Só faz leitura. O token fica cifrado neste NewOS e nunca vai para o Manager;
  o certificado do Proxmox é fixado no primeiro acesso e, se mudar, o token não
  é enviado até alguém aceitar. O que não deu para ler aparece como não
  coletado, com o motivo.
