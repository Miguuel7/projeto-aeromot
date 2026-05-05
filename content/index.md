---
title: Projeto Aeromot
description: Wiki técnica do dispositivo discreto de segurança pessoal com ESP32-C3, BLE, GPS, GSM e bateria recarregável.
tags:
  - aeromot
  - esp32
  - ble
  - gps
  - gsm
  - seguranca-pessoal
  - iot
---

# Projeto Aeromot

> Segurança pessoal discreta, simples e acessível — criando elos de proteção quando mais importa.

O **Projeto Aeromot** é uma proposta de dispositivo compacto de emergência pessoal. A ideia é permitir que uma pessoa acione um alerta de forma discreta, enviando informações importantes como localização, bateria e identificação básica para contatos confiáveis ou para um sistema intermediário.

Esta wiki organiza o projeto para pesquisa, prototipagem, compras, produção, testes e apresentação pública.

---

## Navegação rápida

### Comece por aqui

- [[Projeto Aeromot/00 - Visão geral/00.1 - Início do projeto|Início do projeto]]
- [[Projeto Aeromot/00 - Visão geral/00.2 - Mapa do projeto|Mapa do projeto]]
- [[00.3 - Roadmap|Roadmap]]
- [[00.4 - Versões do produto|Versões Standard e Pro]]

### Hardware

- [[01.1 - Comparação de placas|Comparação de placas]]
- [[01.2 - ESP32-C3 Super Mini|ESP32-C3 Super Mini]]
- [[01.3 - XIAO ESP32-C3|XIAO ESP32-C3]]
- [[01.4 - TTP223 Touch Sensor|TTP223 Touch Sensor]]
- [[01.5 - TP4056 USB-C|TP4056 USB-C]]
- [[01.6 - GPS NEO-M8N|GPS NEO-M8N]]
- [[01.7 - SIM800L|SIM800L]]
- [[01.8 - Baterias LiPo|Baterias LiPo]]

### Software

- [[02.1 - Arquitetura do sistema|Arquitetura do sistema]]
- [[02.2 - Fluxo de emergência|Fluxo de emergência]]
- [[02.3 - Firmware ESP32|Firmware ESP32]]
- [[02.4 - BLE e configuração por app|BLE e configuração por app]]
- [[02.5 - Aplicativo|Aplicativo]]
- [[02.6 - Servidor e API|Servidor e API]]

### Produção

- [[03.1 - Ferramentas necessárias|Ferramentas necessárias]]
- [[03.2 - Materiais de consumo|Materiais de consumo]]
- [[03.3 - Lista de compras|Lista de compras]]
- [[03.4 - Linha de produção|Linha de produção]]
- [[03.5 - Checklist de montagem|Checklist de montagem]]
- [[03.6 - Testes de qualidade|Testes de qualidade]]

### Design e case

- [[04.1 - Case 3D|Case 3D]]
- [[04.2 - Regras de encaixe|Regras de encaixe]]
- [[04.3 - Organização interna|Organização interna]]
- [[04.4 - Identidade visual|Identidade visual]]

### Segurança, ética e limitações

- [[05.1 - Segurança elétrica|Segurança elétrica]]
- [[05.2 - Segurança digital|Segurança digital]]
- [[05.3 - Limitações reais|Limitações reais]]
- [[05.4 - Uso responsável|Uso responsável]]

### Referências

- [[99.1 - Links oficiais|Links oficiais]]
- [[99.2 - Termos de pesquisa|Termos de pesquisa]]
- [[99.3 - Glossário|Glossário]]

---

## Status atual

| Área | Status |
|---|---|
| Ideia central | Definida |
| Componentes principais | Em comparação |
| Wiki | Organizada para Quartz |
| Firmware | Base conceitual |
| App | Planejamento |
| Case 3D | Em definição |
| Produção | Planejamento inicial |
| Testes | A preparar |

---

## Aviso importante

Este projeto envolve bateria LiPo, eletrônica compacta e comunicação de emergência. Antes de uso real, é obrigatório realizar testes de segurança, autonomia, estabilidade, sinal, aquecimento, carregamento e confiabilidade.

O Aeromot não deve ser apresentado como substituto de serviços oficiais de emergência. Ele é um apoio tecnológico para aviso rápido e localização.
