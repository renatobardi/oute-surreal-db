# AGENTS.md

SurrealDB central dos projetos oute, no LXC `oute-surreal-db` do `oute-server`: um namespace por projeto. **Este repositório é a fonte da verdade do banco.** Se o servidor diverge daqui, ou o servidor está errado ou falta um PR.

## Antes de mexer

- O desenho e os porquês estão em `docs/DESIGN.md`, a operação em `docs/OPERATIONS.md` e o estado entre sessões em `SUMMARY.md`.
- Testes: `./tests/init_surreal.test.sh` e `python3 -m unittest discover -s tests -p 'test_*.py'`. Os de integração sobem um SurrealDB real em Docker. Scripts de shell: `bash -n`.
- Scripts em `ops/` rodam **no Mac** e alcançam o host por ssh. Scripts em `scripts/` rodam **dentro** do LXC.

## Operação em produção

As regras valem para todos os repositórios do parque e estão em `oute-infra-ops/docs/agents/operations.md`. As que mais pesam aqui:

- **Uma ação numerada por vez.** O dono roda os comandos; o agente não alcança o host. Diga qual saída esperar e o que significa "pare".
- **Segredos** (senha root, senhas dos usuários) são gerados no LXC e mostrados uma vez no terminal do dono, que os guarda no Vaultwarden. Nunca no chat, numa linha de comando ou num arquivo. Um segredo que vazou é rotacionado (`ops/rotate_and_show_credentials.sh`).
- **Rodar o `ops/provision_lxc.sh` de novo é uma mudança em produção:** avise antes. Ele reaplica o firewall e sobe o compose.
- **Edição manual no LXC vai para este repo no mesmo dia.** Em 2026-12-11, a liberação do host na 8000 existia só no servidor; rodar o script de novo teria quebrado o backup semanal (corrigido no #17).

## Firewall do LXC (`inet oute_sdb`)

Gerado pelo `ops/provision_lxc.sh`: mude o script, não o `/etc/nftables.conf`. Quem alcança a 8000:

| Origem | Por quê |
|---|---|
| Os LXCs clientes (`SURREAL_CLIENT_IPS`) | Os apps |
| O host (`HOST_GW_IP`) | O backup semanal `surreal-platform` do oute-infra-ops (ADR-0015) roda no host |
| O Uptime Kuma (`MONITOR_IP`) | O monitor de porta por LXC, gerado do catálogo. Sem o accept, o monitor fica vermelho |

- Containers Docker do host também saem com o IP do host, mas a tabela `inet oute_isolation` do host os derruba antes. O teste de isolamento no fim do script confere isso a cada execução; se ele falhar, pare.
- O hook `forward` vê a porta **depois** do DNAT do Docker. Aqui a porta publicada e a do container são a mesma (8000), mas não presuma isso em outro LXC.
- `lxc exec` dentro de laço lê o stdin: use `</dev/null`, senão os comandos seguintes não rodam e nada avisa.

## Tailscale

O Tailscale do host e das LXCs atualiza sozinho (`tailscale set --auto-update`, oute-infra-ops ADR-0021). O `ops/upgrade_tailscale_host.sh` só serve se o auto-update for desligado.
