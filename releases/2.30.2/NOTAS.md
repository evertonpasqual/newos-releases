# NewOS 2.30.2


### NBackup: Cisco Business (CBS220, CBS250/350, SG)
- Novo fabricante **Cisco Business (CBS / SG)**. Esses switches aceitam o SSH sem senha e pedem `Username:` e `Password:` já dentro da sessão. O NBackup agora faz esse login sozinho.
- Quem cadastrou um desses switches como **Cisco IOS** não precisa trocar: quando o SSH recusa a senha, o NBackup tenta de novo com o login dentro da sessão antes de dar a falha.
- Senha errada num Cisco Business aparece como "Usuario ou senha recusados", não como falta de conexão.
