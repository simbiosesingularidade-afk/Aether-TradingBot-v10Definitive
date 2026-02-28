# 📈 Aether Trading Bot v10 - Definitive Edition
Sistema autônomo de Algorithmic Trading rodando 24/7, desenvolvido em **Python** e otimizado para operação em nuvem (VPS Ubuntu).
## 🚀 Sobre o Projeto
O Aether v10 é um agente financeiro inteligente desenhado para monitorar 22 ativos em tempo real na Binance, executando estratégias de _momentum_ (RSI, Breakout, Squeeze) com gestão de risco dinâmica via ATR (Average True Range).
## 🧠 Arquitetura & Tecnologias
- **Backend:** Python 3 (asyncio)
- **Integração:** `ccxt.async_support` para execução de ordens assíncronas via API da Binance.
- **Gestão de Risco:** Critério de Kelly dinâmico para alocação de banca, limites diários de capital (Daily Stop Loss).
- **Dashboard Web:** Servidor Threaded nativo em Python (porta 3000) com Basic Authentication.
- **Mensageria:** Alertas em tempo real e comandos via API do Telegram.
- **DevOps:** Deployment em VPS com Linux (Ubuntu), gerenciado via `systemd` para alta disponibilidade (Uptime 99.9%) e logs gerenciados por `logrotate`.
## 🛡️ Destaques de Engenharia
- Sistema de *Sync Recovery*: Mecanismo de autocorreção em caso de dessincronização de saldo com a exchange.
- Threading e rotinas em background para não travar a execução assíncrona do mercado.
- Backup automatizado do state (`cron.hourly`).
