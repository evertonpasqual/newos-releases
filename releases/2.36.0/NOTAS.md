# NewOS 2.36.0


### Acesso remoto: colaborador (com o NewOS Manager 1.36)
- Outro analista pode acompanhar uma sessão aberta, **só vendo**:
    - O NewOS confere o pedido assinado pelo Manager, a sessão do dono aberta e o mesmo equipamento.
    - Entra na mesma conexão em modo **somente leitura** e descarta teclado, mouse, colar e tamanho de tela do colaborador.
- No máximo **um** colaborador por sessão. Quando o dono sai, o colaborador sai junto.
- O painel mostra "acompanhando Fulano (só vê)" nas sessões abertas e "acompanhou" no histórico.

### Docker: falta de memória e limites
- Container que o kernel matou por falta de memória mostra **faltou memória** (vezes em 24 h) e o limite atual. É o caso de container "que fica reiniciando quando uso".
- Botão **Limites**: muda memória e CPU na hora (`docker update`, sem recriar nem reiniciar). O valor fica guardado para as próximas atualizações da imagem e respeita o teto do Docker.

### Visual
- Favicon novo: só o escudo da NewFront, nítido em 16, 32 e 180 px, e não mais o logo inteiro esticado.
