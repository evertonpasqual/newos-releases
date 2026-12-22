# NewOS 2.57.0


- **Bareos 26, travado na versão aprovada.** O módulo Backup instala o Bareos
  26.0.0 de uma cópia nossa dos pacotes oficiais da comunidade, com a
  assinatura original do Bareos. O repositório público só guarda a versão do
  momento, então dois NewOS instalados em dias diferentes podiam ficar com
  versões diferentes, sem teste. O `apt` não troca mais a versão do Bareos
  sozinho.
- **Atualizar o Bareos pelo painel** (Backups › Ajustes › Versão do Bareos).
  Quem está no 25 vê o aviso na Visão geral. O NewOS baixa os pacotes antes de
  mexer em qualquer coisa, guarda uma cópia do catálogo e da configuração,
  atualiza, converte o catálogo e confere se o Bareos responde. Rotinas,
  clientes, histórico e volumes continuam. Não começa com backup em andamento
  nem com pouco espaço em `/var`.
- **Backup do sistema com catálogo de um Bareos anterior** é convertido na
  restauração.
- **Correção:** numa instalação nova, o destino padrão "File" podia ficar com o
  nome do servidor no lugar do IP, e os clientes remotos não conectavam.
- `scripts/bareos-mirror.sh` guarda a versão aprovada;
  `scripts/dev/backup-upgrade-test.sh` testa a migração.
