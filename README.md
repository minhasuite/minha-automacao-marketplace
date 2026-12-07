# Minha Automação · Marketplace

Catálogo de pacotes do [Minha Automação](https://github.com/minhasuite/minha-automacao),
como a lista padrão do HACS no Home Assistant. A aba **Pacotes › Explorar**
do Minha Automação (web e app) lê o [`index.json`](index.json) deste
repositório. Você escolhe um pacote, vê o que entra e só então instala.

## O que é um pacote

Um pacote é um **manifesto versionado** (`minha-automacao.json`) com itens
que entram nos registros que já existem na casa:

| Tipo | Vira |
| --- | --- |
| `blueprint` | modelo de automação ou script, preenchido pela pessoa |
| `helper` | helper (seletor, número, texto, contador…) |
| `dashboard` | painel pronto |
| `device_map` | mapa de aparelho Tuya ou Xiaomi (códigos, propriedades) |
| `card` | card de painel em JavaScript, que roda isolado num iframe e não comanda nada |
| `automation` | automação pronta (por um blueprint ou pela definição), que entra desligada |
| `scene` | cena gravada, que só roda quando a pessoa aciona |
| `alert_rule` | regra de alerta, que avisa pelos canais padrão da instalação |

Um **kit** é um pacote com papéis (`fields`: portão, bomba, câmeras…): na
prévia, a pessoa diz qual aparelho da casa faz cada papel e o kit instala
tudo de uma vez. Instalar não aciona nada.

**Nunca código no servidor.** Pacote é só dado: cada item é validado pelo
próprio registro e nada do pacote é executado no servidor da casa.
Integrações com código (agenda, Alexa, Tuya…) fazem parte do núcleo, que é
aberto: entram por pull request em
[minhasuite/minha-automacao](https://github.com/minhasuite/minha-automacao).

O formato completo do manifesto está em
[docs/pacotes.md](https://github.com/minhasuite/minha-automacao/blob/master/docs/pacotes.md).

## Pacotes oficiais

| Pacote | O que faz |
| --- | --- |
| [Luz por movimento](packages/luz-por-movimento) | acende com movimento e apaga depois de um tempo parado, opcionalmente só num horário |
| [Aviso de porta aberta](packages/aviso-porta-aberta) | avisa no celular quando algo fica aberto além do tempo |
| [Modo da casa](packages/modo-da-casa) | seletor Em casa / Fora / Noite / Férias e o modelo "ao sair, desligar" |
| [Casa com portão, piscina e câmeras](packages/casa-portao-piscina-cameras) | kit: aviso e alerta de portão aberto, horário do filtro, cena Saindo de casa e painel com câmeras |
| [Loja pequena](packages/loja-pequena) | kit: luzes da vitrine por horário, aviso de porta aberta e de movimento fora do horário, alerta de porta esquecida aberta e painel com câmeras |
| [Apartamento](packages/apartamento) | kit: alerta de porta de entrada aberta, cena Saindo de casa (luzes e ar-condicionado) e painel |
| [Galpão ou oficina](packages/galpao-oficina) | kit: alerta de motor ou bomba ligado há tempo demais, de porta aberta e de temperatura alta, e painel |

## Instalar sem o catálogo

Na aba **Pacotes › Instalados**, cole a URL de qualquer repositório que siga o
padrão:

- `https://github.com/dono/repo`: o manifesto fica na raiz;
- `https://github.com/dono/repo/tree/main/pasta`: o manifesto fica numa pasta;
- `https://gitlab.com/grupo/repo`;
- a URL https direta do `minha-automacao.json`.

## Outros catálogos

O servidor lê o catálogo oficial por padrão. `PACKAGES_CATALOGS` no `.env`
(URLs https separadas por espaço) troca ou soma outros catálogos no mesmo
formato do `index.json`. Para somar, inclua a URL oficial na lista:
`https://raw.githubusercontent.com/minhasuite/minha-automacao-marketplace/main/index.json`.

## Publicar o seu

Veja [CONTRIBUTING.md](CONTRIBUTING.md).

## Licença

Apache 2.0, como o Minha Automação. Cada pacote de terceiros diz a sua.
