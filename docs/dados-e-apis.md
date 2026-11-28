# Dados e APIs

## O que fica salvo no aparelho

Tudo passa por `load`/`save` de `src/storage.ts`, que gravam JSON no `localStorage` com o prefixo **`bichodex:`** e ignoram falhas (modo anônimo, cota cheia). O `load` confere o formato do que leu (ver [Versão do formato e validação](#versão-do-formato-e-validação)).

| Chave | Quem grava | Conteúdo |
|---|---|---|
| `bichodex:place` | App | `{ lat, lng, label }` (coordenadas arredondadas, ~1 km) |
| `bichodex:radius` | App | raio em km (padrão 10) |
| `bichodex:seen` | App | `number[]`: ids avistados, na ordem da marcação |
| `bichodex:zoo` | App | ids vistos em zoológico |
| `bichodex:seenAt` | App | `{ [id]: "AAAA-MM-DDTHH:MM" }`: quando foi visto |
| `bichodex:progress` | App via `missions.ts` | sequência, recorde e missões do dia |
| `bichodex:trail` | App | trilha em andamento ou encerrada (`TrailState`; `ended` só existe depois de encerrar) ou `null` |
| `bichodex:daily` | `highlights.ts` | cache do bicho do dia (data, local, raio, espécie) |
| `bichodex:game2048` | `Game2048.tsx` | recorde `{ score, maxTile }` |
| `bichodex:theme`, `bichodex:intensity`, `bichodex:textSize` | `themes.ts` | aparência |

Chaves de controle (não são dados da pessoa e **não entram no backup**):

| Chave | Quem grava | Conteúdo |
|---|---|---|
| `bichodex:schemaVersion` | `storage.ts` (`migrarArmazenamento`, `restoreBackup`) | versão do formato salvo (hoje 2) |
| `bichodex:lastBackupAt` | `storage.ts` (`registrarBackupFeito`, `restoreBackup`) | data ISO da última cópia exportada ou importada |
| `bichodex:backupSnoozedAt` | `storage.ts` (`adiarLembreteDeBackup`) | data ISO em que a pessoa tocou em "Depois" no lembrete |
| `bichodex:<chave>:corrupt` | `storage.ts` (`load`) | texto bruto de uma chave que estava ilegível ou fora do formato |

Os jogos do Biodiversigames rodam na mesma origem (iframe) e gravam no mesmo `localStorage`, mas **sem** o prefixo: `parentes:*`, `conexoes:*`, `onde-vive:*` (ver [Biodiversigames](biodiversigames.md)).

Não há IndexedDB. O único Cache Storage é `bichodex-v1`, do service worker.

### Versão do formato e validação

O formato salvo tem um número de versão, `VERSAO_DO_FORMATO` em `storage.ts`, gravado em `bichodex:schemaVersion` e no campo `version` do backup.

| Versão | O que é |
|---|---|
| 1 | Formato original. Não gravava `schemaVersion`: dados sem essa chave são da versão 1. |
| 2 | Mesmas chaves. `seen` e `zoo` são listas de ids inteiros sem repetição (a ordem de `seen` é mantida, porque é o número da dex) e `seenAt` só tem textos. |

- **Migração ao abrir**: `main.tsx` chama `migrarArmazenamento()` antes de montar o app. Se a versão salva é menor que a atual, os dados passam pela cadeia `MIGRACOES` (uma função por versão, `migrarV1paraV2`...) e são regravados de uma vez só; se a gravação falhar, tudo volta como estava. Versão igual: não faz nada. Versão **maior** (dados gravados por um app mais novo): não toca em nada.
- **Validação ao ler**: `load` confere o valor com o validador da chave (`VALIDADORES`, um por chave da tabela acima). Se o texto não é JSON ou está fora do formato, o app **não quebra**: o texto bruto é copiado para `bichodex:<chave>:corrupt`, a chave original é apagada e `load` devolve o valor padrão. A cópia `:corrupt` fica lá para recuperar à mão (pelas ferramentas do navegador); uma nova falha na mesma chave sobrescreve a anterior. Chaves sem validador são lidas como estão.
- Os validadores conferem só o necessário para o app não quebrar e aceitam campos a mais. Ao acrescentar um campo **obrigatório** a uma chave, crie uma migração que preencha o campo; sem isso, o validador mandaria os dados antigos para `:corrupt`.

A receita para mudar o formato está em [Manutenção](manutencao.md#mudar-o-formato-de-um-dado-salvo).

### Armazenamento persistente

Quando a dex tem pelo menos uma espécie, o App chama `pedirPersistencia()` (`navigator.storage.persist()`), que pede ao navegador para não apagar os dados do site quando faltar espaço. Cada navegador decide do seu jeito (o Chrome concede sozinho para sites instalados ou muito usados; o Firefox pergunta à pessoa); se negar, nada muda. Isso **não protege** contra a pessoa limpar os dados do site: para isso existe o backup.

### Backup

`exportBackup` gera um JSON `{ app: 'bichodex', version, exportedAt, data }` com as chaves `bichodex:` de dados (as de controle ficam de fora) e `version` igual à `VERSAO_DO_FORMATO`; `Backup.tsx` baixa como `bichodex-AAAA-MM-DD.json` e anota a data em `lastBackupAt`.

`parseBackup` lê o arquivo e confere a versão:

- **versão menor** que a do app (ou arquivo sem `version`, tratado como 1): os dados passam pelas mesmas migrações e a cópia é aceita;
- **versão maior**: a cópia é recusada com o motivo `versao-mais-nova`, e o Backup pede para atualizar o app antes de importar;
- arquivo que não é uma cópia do Bichodex: motivo `invalido`.

Depois de migrar, cada chave conhecida passa pelo validador: a que estiver fora do formato sai da cópia e entra em `ignoradas` (o Backup avisa quantos itens vão ficar de fora antes de a pessoa confirmar).

`restoreBackup` apaga as chaves atuais e grava as do arquivo, mais `schemaVersion` e `lastBackupAt` (a data da cópia); o app recarrega depois. Se a gravação falhar no meio (cota cheia), ele desfaz e devolve os valores antigos, e o Backup avisa que os dados foram mantidos. As chaves `:corrupt` não são apagadas pela restauração.

- As estatísticas dos jogos do Biodiversigames **não entram** no backup (não têm o prefixo).
- Backups antigos continuam sendo importados: é para isso que cada mudança de formato precisa da sua migração.

### Lembrete de backup

No alto da Minha dex, `LembreteDeBackup` (`Backup.tsx`) mostra um aviso com "Exportar dados" e "Depois" quando `lembreteDeBackupDevido` diz que é hora: a pessoa tem pelo menos 5 espécies avistadas e não exportou, importou nem adiou nos últimos 30 dias (`LEMBRETE_MINIMO_DE_ESPECIES` e `LEMBRETE_INTERVALO_EM_DIAS`).

## APIs externas

Todas públicas, sem chave. Todas as chamadas do app estão em `src/api.ts`.

| Serviço | Endereço | Para quê |
|---|---|---|
| iNaturalist | `https://api.inaturalist.org/v1/observations/species_counts` | Lista da região, candidatos ao bicho do dia e ao 2048, contagens |
| | `/observations/iconic_taxa_species_counts` | Números das categorias |
| | `/observations` | Registros recentes do mapa |
| | `/taxa/{id}` | Ficha (fotos, Wikipédia, classificação); lotes de 30 ids na dex |
| | `/taxa?q=` | Busca no mundo todo |
| BigDataCloud | `https://api.bigdatacloud.net/data/reverse-geocode-client` | Nome do lugar a partir das coordenadas |
| Open-Meteo | `https://geocoding-api.open-meteo.com/v1/search` | Busca de cidade |
| OpenStreetMap | `https://tile.openstreetmap.org/{z}/{x}/{y}.png` | Mapa da aba Mapa (com atribuição) |
| CDN de fotos do iNaturalist | `inaturalist-open-data.s3.amazonaws.com` | Fotos |

Os parâmetros comuns das buscas por área (`areaParams`) são: círculo `lat`/`lng`/`radius`, só registros verificáveis, `locale=pt-BR` e, com o filtro "em risco", `threatened=true`.

**Limite de uso**: o iNaturalist limita requisições por minuto. A busca por nome dispara várias páginas em sequência; evite criar recursos que façam muitas chamadas em laço. As fichas (`fetchTaxon`) ficam guardadas na memória da página depois da primeira busca: a ficha, o cartão e o colorir da mesma espécie fazem uma requisição só.

### Fotos em canvas (CORS)

O cartão de conquista e a página de colorir desenham fotos em `<canvas>`. Para o canvas não ficar "contaminado" (o que faz `toBlob`/`getImageData` falharem), as fotos são baixadas por `loadImage` (`shareCard.ts`) com `fetch` em `mode: 'cors'` e `cache: 'reload'`. O `reload` é necessário porque as `<img>` da lista já deixaram no cache do navegador respostas sem cabeçalho CORS. Só são usadas fotos com licença Creative Commons sem "nd" (`isReusable`, em `src/photos.ts`, junto com `largeUrl`).

## Service worker (`public/sw.js`)

Registrado só em produção.

- `install` ativa na hora (`skipWaiting`); `activate` apaga caches com outro nome e assume as abas abertas (`clients.claim`).
- Só intercepta **GET da mesma origem**. APIs e fotos passam direto, sem cache.
- Estratégia "rede primeiro": busca na rede (navegações com `cache: 'no-cache'`, porque o GitHub Pages manda guardar por 10 min), guarda a cópia (só de respostas de sucesso) e, sem rede, serve a cópia. Navegação sem cópia recebe a página inicial (as rotas são por `#`).
- Para jogar fora o cache antigo de todo mundo, troque o nome `bichodex-v1`.

## Aviso de atualização (`src/updates.ts` + `UpdatePrompt.tsx`)

Não depende do service worker. `watchForUpdates` baixa `./` com `no-store` e compara o nome do script `assets/index-<hash>.js` com o da página aberta. Confere quando o app volta a ficar visível e a cada 30 min enquanto está visível. Ao achar versão nova: fora dos jogos, recarrega sozinho; dentro de `#/jogos`, mostra um cartão com "Atualizar" (para não perder a partida).

Se a saída do Vite deixar de gerar `assets/index-*.js`, a detecção para **em silêncio**.
