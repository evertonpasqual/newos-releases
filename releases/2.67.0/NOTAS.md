# NewOS 2.67.0


- **Envio de arquivo só depois do login**: em Sistema › Backup (restaurar) e no importar do Prometheus, o servidor recebia o
  arquivo inteiro, até 4 GB, antes de conferir o login. Quem estivesse na mesma rede conseguia encher o disco sem ter senha.
  Agora o painel confere primeiro e recusa sem receber.
- **NBackup › Vencimentos**: as licenças da FortiGate que ainda apareciam em inglês ganharam nome em português.
- Corrigido: consultar um job de backup que não existe, ou com o módulo desligado, dava erro interno em vez da mensagem.
- Teste novo e fixo antes de cada versão: passa por todas as telas e ações do painel sem login, com conta somente leitura e
  com pedido vindo de outro site, e confere que nenhuma tela mostra senha ou chave guardada.
