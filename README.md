# Sistema IoT com MQTT e Docker

Este repositório reúne os dois módulos principais do sistema:

- **`servidor/`** – Infraestrutura central: broker MQTT seguro (TLS/mTLS), consumidor com fallback, InfluxDB, PostgreSQL, backup automático (Ofelia) e servidor HTTPS para atualização remota de dispositivos.
- **`cliente/`** – Simulação de dispositivos IoT: gerador de dados falsos (temperatura, umidade, CO₂, etc.) e sender MQTT com armazenamento local em SQLite (fallback) e envio seguro via mTLS.

Os dois módulos são independentes, mas projetados para trabalhar juntos.

## Compatibilidade via tags/releases

**Ambos os módulos seguem o mesmo sistema de numeração de tags/releases.**  
Uma mesma versão (ex.: `v2.0.0`) no servidor e no cliente garante compatibilidade total entre eles.

Use sempre releases com o mesmo número nos dois módulos para evitar problemas de comunicação ou de formato dos dados.

## Visão geral da arquitetura
[Simulador (cliente)] -> [mqtt-sender (cliente)] -> [Broker MQTT (servidor)] -> [Consumidor (servidor)] -> [InfluxDB/PostgreSQL]


- O **cliente** gera dados e os envia ao broker com mTLS. Se o broker estiver offline, os dados são guardados em SQLite e reenviados quando a conexão.
- O **servidor** recebe as mensagens, armazena séries temporais no InfluxDB (com fallback local) e metadados no PostgreSQL. Backups diários são feitos automaticamente.
- O servidor também fornece atualização remota: os clientes consultam um endpoint HTTPS e, se houver uma nova release compatível, baixam e instalam a atualização via script `install.sh`.

## Como usar

Cada módulo possui seu próprio `docker-compose.yml` e documentação interna.

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/iot-mqtt-system.git
   cd iot-mqtt-system

2. Acesse o módulo desejado e siga as instruções do respectivo README:
    - servidor/README.md
    - cliente/README.md
