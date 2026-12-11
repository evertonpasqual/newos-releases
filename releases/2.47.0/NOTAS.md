# NewOS 2.47.0


- **Reiniciar pelo Manager**: o NewOS aceita a ordem de reinício do NewOS
  Manager 1.54 (para quando o Debian pede reinício depois de um kernel novo).
  Recusa se houver atualização do sistema em andamento.
- Varredura de vulnerabilidades: "Módulo Docker ligado" aparecia como
  desligado com o Docker ligado (a conferência dependia de um arquivo que o
  módulo Docker só cria quando a pasta de dados muda) e o OpenVAS não ligava.
- Varredura: "gvmd: Error in host specification" ao rodar um agendamento com
  um IP sozinho no alvo ou em "Não varrer" (o IP ia como x.x.x.x/32, que o
  motor recusa). Agora vai só o IP; agendamentos já salvos funcionam sem
  editar.
