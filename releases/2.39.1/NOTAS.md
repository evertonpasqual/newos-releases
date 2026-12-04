# NewOS 2.39.1


- Prometheus › Alvos › FreeSWITCH: novo **Exporter já instalado lá**, para
  quando o freeswitch_exporter já roda no próprio servidor do FreeSWITCH
  (porta 9282). Sem senha no NewOS: informe o endereço do exporter e, se ele
  usa `/probe`, o alvo (ex.: `tcp://localhost201:8021`). Cada servidor vira
  o job `freeswitch-<id>` com instance = nome, rótulos do cluster e o botão
  Testar (exporter e ESL ok, chamadas agora). Substitui os jobs extras
  importados de outro Prometheus.
