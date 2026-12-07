# NewOS 2.42.1


- **Tela de entrada animada**: uma faísca de luz corre pelas linhas da
  constelação, acendendo cada ponto ao chegar e passando por todos.
- **Código do MFA no verso do cartão**: com o MFA ligado, a senha certa não
  troca mais a tela; o cartão de entrada vira (efeito 3D, com um brilho de
  vidro passando) e pede o código de 6 dígitos no verso. Senha ou código
  errado fazem o cartão tremer com o aviso no próprio cartão; "Voltar ao
  login" desvira. Sem JavaScript tudo continua funcionando como antes, e
  abrir /login/mfa direto mostra o cartão já virado (o `login_mfa.html`
  saiu; o `login.html` faz as duas faces).
- Quem pede menos movimento no sistema (`prefers-reduced-motion`) não vê a
  faísca nem a virada animada.
