# painelLoveFit (LOVE FIT Bot v2) — contexto do projeto

Chatbot de WhatsApp da academia LOVE FIT, com painel web: telas e menus do bot, conversas e fila de atendimento, conexão do WhatsApp por QR Code, blacklist, configurações por unidade (horários e feriados), simulador, log e auditoria. Suporta várias franquias. Substitui o bot antigo, que usava Evolution API + n8n.

Visão geral do servidor: [`../CONTEXTO.md`](../CONTEXTO.md). Detalhes em:
- [`README.md`](README.md): operação e decisões de comportamento;
- `lovefit-spec/`: constitution, spec, deploy e o `CLAUDE.md` da especificação;
- `plan.md`, `tasks.md`, `roadmap.md`;
- [`deploy-vps.md`](deploy-vps.md): passo a passo na VPS;
- `Cloudflare-LoveFit-Config.pdf` e `docs/cloudflare-config.html`: túnel, DNS e Access.

Repositório: `github.com/DavidSantanaks/painel-love-fit` (**privado**), branch `main`.

## Stack

- **Next.js 15** (React 19, TypeScript, Tailwind) num único container: painel, API, webhook e worker.
- **Prisma 6** + **PostgreSQL 15**. A Evolution usa outro banco (`evolution`) no mesmo Postgres.
- **Redis 7** (fila e cache).
- **Evolution API v2.3.7** para o WhatsApp, sem porta publicada (só o app fala com ela).
- **Cloudflare Tunnel** (`cloudflared`, profile `tunnel`).
- **Testes:** Vitest. O motor de conversa é uma função pura (`src/engine/engine.ts`), testada sem WhatsApp.

## Estrutura

```
src/                 app Next.js (painel, API, webhook, worker); src/engine/ = motor do bot
prisma/              schema.prisma e migrations
scripts/             seed, create-admin, create-franchise, import-blacklist, import-content, purge, backup.sh, restore.sh
docker/              entrypoint.sh (migra e faz seed na 1ª subida), postgres-init.sh (cria o banco da Evolution)
docker-compose.yml   projeto "lovefit-bot", rede gym-network
manage.sh            atalhos: up|start|stop|restart|status|logs|update|backup|admin
lovefit-content.private.json   textos reais (Pix, favorecido). PRIVADO, não versionar nem expor
```

## Desenvolvimento

```bash
npm install
npm test && npm run typecheck
```

## Deploy

**Destino: VPS da Hostinger, não o ksserver.** Neste servidor fica só o código: não há `.env` e nenhum container `lovefit-bot` roda aqui.

Na VPS, num projeto Compose separado, sem tocar no `taverna-livekit` que também roda lá:
```bash
cp .env.example .env && chmod 600 .env    # segredos: openssl rand -hex 32
./manage.sh up                             # docker compose -p lovefit-bot up -d --build
./manage.sh update                         # git pull --ff-only + rebuild
./manage.sh admin --email x --name "Nome"  # cria o admin (a senha aparece uma vez)
./scripts/backup.sh | ./scripts/restore.sh AAAAMMDD-HHMMSS
```
- O painel é publicado só em `127.0.0.1:${PANEL_PORT:-3000}`. O acesso público entra pelo túnel (`COMPOSE_PROFILES=tunnel` + `TUNNEL_TOKEN`).
- O container `app` aplica as migrações e faz o seed na primeira subida.

**Volumes antigos no ksserver:** `gym_postgres_data`, `gym_redis_data`, `gym_evolution_instances` e `gym_n8n_data` são do bot **antigo** (n8n). Têm dados e aguardam decisão do dono. Não apague.

## Regras

- Privacidade: a Evolution não guarda histórico de mensagens. Não ligue isso.
- Chave Pix, favorecido e blacklist reais ficam fora do git.
- Antes do go-live, siga o checklist "Antes do go-live" do README.
