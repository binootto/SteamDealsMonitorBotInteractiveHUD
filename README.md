# Steam Deals Monitor Bot & Interactive HUD

Sistema composto por um bot assíncrono em Python (`bot.py`) para monitorar promoções na **Steam Store Brasil (`cc=br`, `l=portuguese`)** e notificar um canal do Discord via *Embed*, integrado a uma interface web interativa (`index.html`) com simulador de fluxo, visualização de persistência em JSON, blocos de comandos com cópia para o *clipboard* e seletor de idiomas (`PT-BR`, `EN`, `DE`).

---

## Visão Geral do Sistema

- **Bot Discord (`bot.py`):** Utiliza `discord.py` (`discord.ext.tasks`) e `aiohttp` para consultar a API pública da Steam a cada **2 horas** (lista em `data/wishlist.json` via `/api/appdetails` e ofertas em destaque via `/api/featuredcategories`), aplica filtro de desconto mínimo (`MIN_DISCOUNT`), evita duplicatas via `data/historico.json` (re-notificando apenas se o desconto aumentar), responde aos Slash Commands `/adicionar`, `/remover`, `/lista` e `/checar`, e envia notificações em `discord.Embed` com imagem de capa, preço original riscado, preço promocional em Reais (`R$`), desconto e link direto para a Steam.
- **Interface Web (`index.html`):** Aplicação *single-file* em HTML5, CSS3 e JavaScript puro com estética *Cyberpunk HUD*, `<canvas>` animado, SVG interativo, simulador do fluxo, logs, prévia de *Embed*, comandos prontos para copiar e troca de idioma em tempo real.

---

## Estrutura de Pastas

```text
steam-deals-bot/
├── data/
│   ├── wishlist.json       # AppIDs monitorados (criado automaticamente)
│   └── historico.json      # Histórico de descontos notificados (criado automaticamente)
├── .env                    # Variáveis de ambiente sensíveis (não versionar)
├── .env.example            # Exemplo das variáveis de ambiente
├── requirements.txt        # Dependências Python
├── bot.py                  # Código principal do bot Discord
├── index.html              # Interface web interativa
└── README.md               # Documentação do sistema