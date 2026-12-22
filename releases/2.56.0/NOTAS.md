# NewOS 2.56.0


- **Ceph S3 (RGW) no Prometheus.** Novo cartão em Monitoramento › Prometheus ›
  Alvos: espaço, objetos e cotas por **cliente** (usuário do RGW) e por
  **bucket** dos clusters Ceph que entregam S3. Usa um coletor próprio do NewOS,
  o `newos-rgw-exporter`, que só lê a API de administração do RGW e foi feito
  para pesar o mínimo no cluster do cliente:
  - consulta o RGW a cada 10 min (dá para escolher de 5 a 60 min), e o
    Prometheus lê o resultado guardado, então os gráficos não ficam com
    buracos;
  - cada rodada faz só 1 lista de usuários, 1 consulta por usuário e 1 lista de
    buckets. Não liga o log de uso e não lê o conteúdo dos buckets;
  - entende cota por usuário e cota por bucket, inclusive a cota padrão de
    bucket do usuário. A métrica marca de onde veio a cota (`origem`);
  - funciona com assinatura S3 v2 ou v4 e com certificado autoassinado do
    ingress (opção na tela). O botão **Testar** explica a falha: rede, chave
    errada, falta de permissão ou API de administração desligada.
- **Script `criar-usuario-rgw.sh`** (link no cartão), para rodar uma vez no
  `cephadm shell`:
  - cria o usuário `newos-monitor` só com `users=read; buckets=read;
    metadata=read`, sem poder criar buckets;
  - mostra as chaves para colar no NewOS e os endereços do ingress;
  - com `--nova-chave` troca a chave, com `--remover` apaga o usuário.
- **Dashboard "NewOS · Ceph S3 (RGW)"** com filtros Cluster › Cliente ›
  Bucket. Mostra:
  - espaço, objetos, clientes, buckets e crescimento em 24 h;
  - o maior uso de cota e uma tabela de clientes e de buckets com a % da cota;
  - gráficos por cliente e por bucket;
  - a previsão de quando cada cota enche.

  O botão Grafana do cartão baixa a dashboard já presa ao cluster.
- **Alertas `rgw`** (pacote NewIO):
  - cota do cliente e do bucket em 80% e 90%, de espaço e de objetos;
  - cota que enche em menos de 7 dias;
  - crescimento anormal: mais de 50% e mais de 50 GB em 24 h;
  - bucket com muitos objetos por shard;
  - coletor parado ou consulta ao RGW falhando.
- **Temperatura dos hosts.** O `instalar-node-exporter.sh --configure` agora
  carrega o driver dos sensores da CPU (Intel `coretemp`, AMD `k10temp`) e o
  deixa fixo para os próximos boots. Antes, os hosts sem o driver apareciam como
  "node_exporter sem hwmon" na dashboard de temperatura. Em máquina virtual a
  etapa é pulada. Se o hardware não tiver nenhum sensor no kernel, o script
  avisa para usar a BMC (iDRAC/iLO) por SNMP.
