# NewOS 2.35.0


### Acesso remoto: confirmação Microsoft a cada conexão (com o NewOS Manager 1.33)
- Quando a NewFront liga a confirmação Microsoft no Manager, o NewOS **fixa** a empresa, o aplicativo e o grupo do Entra ID na primeira conexão. A partir daí, ele só abre uma sessão se o pedido trouxer o login do analista na Microsoft:
    - assinado pela Microsoft (o NewOS busca as chaves públicas direto em `login.microsoftonline.com`, nunca pelo Manager);
    - da empresa e do aplicativo fixados, com o analista no grupo autorizado;
    - preso àquele pedido (equipamento, protocolo, analista) e de um login feito na hora;
    - usado uma vez só, mesmo depois de reiniciar o serviço.
- Assim, **quem invadir o Manager não abre sessão**: a assinatura do Manager sozinha deixa de bastar.
- O Manager não consegue desligar nem trocar o que ficou fixado. Só o cliente desfaz, em **Acesso remoto › Esquecer a chave do Manager**.
- A tela do Acesso remoto mostra **Confirmação Microsoft: exigida**, e o histórico mostra a conta Microsoft conferida em cada acesso.
- Precisa de saída para `login.microsoftonline.com` (443).
