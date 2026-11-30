# NewOS 2.31.0


### NShare: pastas remotas (Windows/SMB e NFS)
- Módulo novo **NShare**. O NewOS conecta numa pasta compartilhada de outro servidor, como um NAS Synology, um Windows ou um Samba. Fica em **Armazenamento › Pastas remotas**.
- **Testar conexão** antes de salvar: o NewOS conecta, grava e lê um arquivo de teste. Se der errado, diz o motivo: senha errada, pasta inexistente, servidor fora do ar ou versão do protocolo.
- A pasta fica em `/mnt/nshare/<nome>` e reconecta sozinha depois de reiniciar ou de uma queda. Uma vigia confere a cada 5 minutos e manda e-mail quando a pasta cai e quando volta (Sistema › Notificações).
- **O disco do NewOS nunca é usado no lugar da pasta remota.** Com ela desconectada, o ponto de montagem fica travado e quem tenta gravar ali recebe erro.
- A senha fica guardada só para o root e não aparece mais na tela nem na linha de comando.
- A pasta remota vira destino para o **NBackup** (aparece na lista em Ajustes), o **Bareos** (Novo destino em disco) e o **backup do sistema** (cópia local). Os três recusam gravar se ela estiver desconectada.
- Não dá para apagar uma pasta remota em uso: troque o destino antes. Desligar o módulo desconecta as pastas e mantém o cadastro. Nada é apagado no servidor remoto.
- Próxima etapa: o NewOS servir as próprias pastas compartilhadas (SMB e NFS), com usuários próprios.
