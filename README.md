# AirSniffer – API / Backend

Este repositório contém a **API REST do sistema AirSniffer**, responsável por **receber, processar, armazenar e disponibilizar** os dados ambientais coletados pelo dispositivo embarcado.

A API atua como a **camada central de integração** entre o firmware (ESP32) e a interface web, garantindo persistência, organização e acesso estruturado às informações.

---

## Contexto do Projeto

O **AirSniffer** é um sistema completo de monitoramento ambiental desenvolvido no âmbito da disciplina **Projeto Integrador IV** do curso de **Ciência da Computação**, com o objetivo de propor uma solução extensionista sob a temática de **sistemas embarcados**.

O projeto está dividido em três repositórios, cada um responsável por uma camada do sistema:

- **airsniffer-firmware** → Coleta e envio dos dados (ESP32)
- **airsniffer-api** → Processamento e persistência dos dados (este repositório)
- **airsniffer-frontend** → Visualização e interação com os dados

---

## Função da API

A API tem como principais responsabilidades:

- Receber dados enviados pelo dispositivo embarcado
- Validar e organizar as informações recebidas
- Persistir os dados em banco de dados relacional
- Disponibilizar endpoints para consumo pelo frontend
- Permitir consultas em tempo real e histórico

Ela segue o modelo **REST**, mantendo o desacoplamento entre hardware e interface.

---

## Arquitetura do Sistema
[ ESP32 + Sensores ] → HTTP / JSON → [ AirSniffer API ] → PostgreSQL → [ Frontend Web ]

Essa arquitetura em camadas facilita:
- Manutenção
- Escalabilidade
- Evolução independente dos componentes

---

##  Endpoints Disponíveis

### 🔹 `GET /`
Endpoint de verificação de status da API.

---

### 🔹 `POST /sensores`
Recebe os dados enviados pelo ESP32.

**Exemplo de payload:**
```json
{
  "temperature": 25.3,
  "humidity": 60.1,
  "aqi": 2,
  "co2_ppm": 520,
  "tvoc_ppb": 120,
  "gases_ppm": 310
}
```
---

### 🔹 `GET /sensores`
Retorna as leituras mais recentes armazenadas no banco de dados.

---

### 🔹`GET /historico?horas=24`
Retorna o histórico de medições referentes ao período especificado.

---

## Banco de Dados
Os dados são armazenados em PostgreSQL, com registros timestampados automaticamente, permitindo análises temporais e visualizações históricas.
O banco utilizado foi o **NeonDB**.

## Tecnologias Utilizadas
- Node.js
- Express
- PostgreSQL
- dotenv
- pg (node-postgres)
