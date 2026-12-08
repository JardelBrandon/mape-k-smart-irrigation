# Sistema de Irrigação Autoadaptativa: Cultivo Inteligente Utilizando MAPE-K

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.XXXXXXX-blue)](https://doi.org/10.5281/zenodo.XXXXXXX)

Repositório oficial dos artefatos de software, instrumentação de borda e registros físicos do protótipo experimental desenvolvido no trabalho **"Sistema de Irrigação Autoadaptativa: Cultivo Inteligente Utilizando MAPE-K"**, vinculado à Escola Politécnica de Pernambuco — Universidade de Pernambuco (UPE / Campus Garanhuns).

---

## Visão Geral da Arquitetura

O sistema implementa um laço de controle autonômico **MAPE-K** (*Monitor, Analyze, Plan, Execute, Knowledge*) híbrido e distribuído sobre barramento assíncrono **MQTT**, desacoplando a instrumentação de borda embarcada da camada de raciocínio contextual.

### Principais Características
- **Fusão Contextual Climática e Botânica:** Integra telemetria local ($U_{\text{solo}}, T_{\text{ar}}, U_{\text{ar}}, S_{\text{nivel}}$) com previsões meteorológicas (**Open-Meteo API**) e parâmetros agronômicos da espécie (**Trefle API**).
- **Cálculo Dinâmico de Pulso:** Ajusta a duração de atuação da bomba ($T_{\text{pulso}}$) com base no déficit hídrico ($\Delta U$), coeficiente de cultivo ($K_c$) e vazão calibrada ($Q_{\text{bomba}}$), aplicando adiamento preventivo (`DEFER_RAIN`) diante de precipitação prevista ($P_{\text{prev}} \ge 5{,}0\text{ mm}$).
- **Quatro Políticas Determinísticas *Fail-Safe*:**
  - **P1 (Partição de Rede):** Comutação automática para `FALLBACK_LOCAL` após $\tau_{\text{net}} = 60\text{ s}$ sem confirmação do *broker*, utilizando parâmetros persistidos na memória flash.
  - **P2 (Indisponibilidade de API):** Expiração de cache ($TTL = 3600\text{ s}$) com postura conservadora ($P_{\text{prev}} = 0\text{ mm}$) para evitar estresse hídrico.
  - **P3 (Degradação Sensorial):** Bloqueio de atuação automática e emissão de alarme após leituras fora de faixa ou estagnadas por mais de $10$ ciclos consecutivos.
  - **P4 (Proteção Eletromecânica):** Interrupção prioritária de hardware/firmware quando o reservatório atinge nível crítico ($S_{\text{nivel}} = 0$).

---

## Estrutura do Repositório

```text
mape-k-smart-irrigation/
├── firmware/
│   └── irrigacao_mapek.ino        # Código-fonte embarcado (WeMos D1 R32 / ESP8266)
├── dashboard/
│   └── index.html                 # Interface Web de telemetria em tempo real (MQTT/WebSockets)
├── docs/
│   ├── dashboard_execucao.png     # Captura de tela do ciclo MAPE-K e APIs em execução
│   └── mvp_bancada/               # Registros fotográficos da montagem física (Mini MVP)
│   └── diagramas/                 # Diagramas da arquitetura proposta
│   └── arquivos/                  # Arquivos de relatórios de apresentação e documentação conjectural
├── LICENSE                        # Licença de uso aberto
└── README.md                      # Documentação técnica e guia de replicabilidade
```

---

## Hardware e Pinagem (Nó de Borda)

- **Microcontrolador:** WeMos D1 R32 (ESP32) / compatível NodeMCU ESP8266
- **Sensor de Umidade do Solo (Capacitivo):** Pino Analógico `A0` (com filtro de média móvel exponencial, $N = 10$ amostras)
- **Sensor de Temperatura e Umidade do Ar:** DHT22 (pino digital configurado no firmware)
- **Sensor de Nível do Reservatório:** Chave de nível digital ($S_{\text{nivel}} \in \{0, 1\}$)
- **Atuador:** Módulo relé optoacoplado acionando minibomba submersível ($5\text{ V}$)

---

## Contratos MQTT (`broker.emqx.io`)

| Tópico | QoS | Retido | Periodicidade / Evento | Descrição |
| :--- | :---: | :---: | :--- | :--- |
| `irrigacao/telemetria` | 0 | Não | $T_s = 30\text{ s}$ | Publica vetor ambiental $\mathbf{x}_t = [U_{\text{solo}}, T_{\text{ar}}, U_{\text{ar}}, S_{\text{nivel}}]$ |
| `irrigacao/estado` | 1 | Sim | Mudança / Periódico | Reporta estado da bomba, modo (`AUTO`/`FALLBACK`) e *heap* livre |
| `irrigacao/comando` | 1 | Não | Sob demanda (Plan) | Envia ordem de atuação com `tx_id` único e duração $T_{\text{pulso}}$ (ms) |
| `irrigacao/alarme` | 1 | Não | Crítico | Canal prioritário para alertas de falha sensorial, rede ou reservatório |

---

## Como Reproduzir

1. **Firmware Embarcado:**
   - Abra `firmware/irrigacao_mapek.ino` na Arduino IDE ou PlatformIO.
   - Instale as bibliotecas `PubSubClient`, `ArduinoJson` e `DHT sensor library`.
   - Configure suas credenciais locais de rede Wi-Fi (`SSID` e `PASSWORD`) e grave na placa WeMos D1 R32.
2. **Dashboard Web:**
   - Abra o arquivo `dashboard/index.html` diretamente em qualquer navegador moderno.
   - O cliente conectará automaticamente via WebSockets seguros ao *broker* público (`broker.emqx.io`) nos tópicos configurados.

---

## Declaração de Transparência no Uso de IA

Em conformidade com a **Portaria CNPq nº 3.004/2026**, declara-se que ferramentas de Inteligência Artificial Generativa (LLM) foram utilizadas exclusivamente como apoio na revisão gramatical, estruturação documental (LaTeX/Markdown) e síntese visual de apresentações. Toda a concepção arquitetural, código-fonte embarcado, dashboard, montagem física e delineamento experimental GQM foram desenvolvidos e auditados integralmente pelo autor.

---

## Como Citar este Material

Caso utilize este repositório, firmware ou protocolo experimental em sua pesquisa, utilize a citação abaixo (atualize o sufixo do DOI após publicar a *Release* no GitHub/Zenodo):

```bibtex
@software{regis2026_mapek,
  author       = {Regis, Jardel Brandon de Araujo},
  title        = {{Sistema de Irrigação Autoadaptativa baseado em MAPE-K e MQTT: Firmware, Dashboard Web e Registros do Protótipo}},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v1.0.0},
  doi          = {10.5281/zenodo.24961455},
  url          = {https://doi.org/10.5281/zenodo.24961455}
}
```

## Autor e Contato

* **Jardel Brandon de Araujo Regis** — Escola Politécnica de Pernambuco, Universidade de Pernambuco (UPE)
* **E-mail:** [jardelbrandon@gmail.com](mailto:jardelbrandon@gmail.com)
