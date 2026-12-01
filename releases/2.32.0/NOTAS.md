# NewOS 2.32.0


### NShare: o NewOS serve as próprias pastas (Windows/SMB e NFS)
- Dois componentes novos no módulo NShare, em Sistema › Módulos: **Servidor Windows (SMB)** e **Servidor NFS**. Cada um só instala o Samba ou o NFS quando é ligado.
- **Armazenamento › Compartilhamentos:**
    - a pasta é criada num disco de dados (ou numa pasta que já existe);
    - pode ser compartilhada por Windows, por NFS ou pelos dois, e os mesmos arquivos aparecem nos dois.
- **Permissões por pasta, no Windows:** cada conta pode ficar sem acesso, só ler ou ler e gravar.
- **Pasta pública** (sem senha):
    - o padrão é só leitura;
    - gravar sem senha exige marcar uma confirmação.
- **NFS** liberado por IP ou rede, só leitura ou leitura e gravação. Só NFSv4 (porta 2049): sem rpcbind e sem mountd expostos.
- **Usuários do compartilhamento:** contas próprias, que não entram no painel, no SSH nem no console.
    - Senha mínima de 8 caracteres.
    - Desativar a conta derruba as conexões abertas dela.
- **Redes autorizadas:**
    - as portas 445 e 2049 só respondem para as redes que você liberar;
    - fora delas o NewOS não responde nada;
    - a tela sugere as redes do próprio servidor.
    - Com o Firewall ligado, o módulo cria o grupo NSHARE, que já vem com as redes internas.
- **Conectados agora e histórico de acessos:** quem entrou em qual pasta, de onde e quando, e as senhas recusadas. A tela de cada conta mostra o histórico dela.
- **Samba endurecido:** sem NetBIOS (portas 137 a 139 fechadas), SMB 2.1 ou mais novo (opção de exigir SMB 3) e opção de exigir tráfego cifrado.
- O backup do sistema leva o cadastro e as senhas das contas. Na restauração, as contas e as pastas voltam.
- Deixar de compartilhar ou desligar os componentes não apaga nenhum arquivo.
