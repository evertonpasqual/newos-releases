# NewOS 2.69.0


- **Login pela Microsoft no painel**, ligado pelo NewOS Manager (1.90) em quem já tem HTTPS. Cada pessoa entra com a própria conta e o
  MFA da empresa. O painel confere sozinho a assinatura da Microsoft e a do Manager.
- A senha local do administrador fica para **emergência**: volta a valer quando o Manager não responde há 5 minutos, quando a Microsoft
  está fora ou quando o painel está sem HTTPS. Por conta, dá para manter a senha local (cliente que administra o próprio NewOS).
- Reiniciar, terminal, agenda de energia e as outras ações que pediam a senha pedem **Confirmar na Microsoft** a quem entrou por ela.
- **Auditoria completa**: toda alteração feita no painel fica registrada com o nome de quem fez, e segue para o Manager.
- Console: `newos-link ms-desligar`, `ms-ligar` e `ms-esquecer`.
- **Docker**: container que só roda uma tarefa e termina (como o que prepara o banco do OpenVAS) não aparece mais como "com
  problema" na Visão geral nem nos avisos.
