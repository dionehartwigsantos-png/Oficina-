# Análise da migração: Claude Artifact → aplicação independente

## 1. Tecnologias
- HTML, CSS e JavaScript puros. Sem framework e sem etapa de build no código do app.
- Fontes Google: Barlow Condensed, Barlow e IBM Plex Mono.
- jsPDF 2.5.1 e jspdf-autotable 3.8.2 (PDF), via cdnjs.
- supabase-js 2.45.4 (novo), via jsDelivr.
- API `BarcodeDetector` do navegador, para ler o código por foto.
- Backend: Supabase (Auth, PostgreSQL, Realtime). Hospedagem: Cloudflare Pages.

## 2. Camadas
| Camada | No Artifact | Agora |
|---|---|---|
| Frontend | um único arquivo HTML de 104 KB | `public/` (HTML, CSS e 11 arquivos JS) |
| Backend | banco de documentos do Claude (`claude.use("db")`) | Supabase (API automática do PostgREST) |
| Banco | 5 coleções de documentos | 5 tabelas + `profiles` no PostgreSQL |
| Login e permissões | menu Compartilhar do Claude | Supabase Auth + níveis + RLS |
| Downloads | `claude.use("downloads")` | download normal do navegador |

## 3. Dependências do Claude e o que as substituiu
| Dependência | Substituição |
|---|---|
| `window.claude.use("db")`: leitura, escrita e atualização ao vivo | `03-supabase.js`: `select`, `upsert`, `update`, `delete` e Realtime. O app continua usando `wset`, `wupd`, `wdel` e o mapa `data`. |
| `window.claude.use("downloads")` | `saveFile()` em `03-supabase.js` (Blob + `<a download>`) |
| Permissões Viewer, Contributor e Editor | níveis leitor, editor e administrador, com RLS no banco |
| Moldura da página (viewport, reset de CSS, regra `[hidden]`, margens de área segura) | recriada no início de `css/app.css` e em `index.html` |
| Tema claro/escuro vindo do Claude | botão "Tema" no cabeçalho (automático, claro, escuro), lembrado no aparelho |
| Logotipo em base64 dentro do HTML | `img/logo.png` (e `logoDataUrl()` para o PDF) |
| Metas `claude:search` e `claude:viewport-fit-sides` | removidas |

## 4. Mapeamento dos dados (documento → tabela)
| Coleção do Artifact | Tabela | Registros | Observações |
|---|---|---|---|
| itens | `itens` | 19 | `id` = código de barras |
| os | `ordens_servico` | 6 | `pecas` em coluna JSONB; `baixa` pode ser nula (registros antigos); `item` com chave estrangeira |
| pendencias | `pendencias` | 3 | `criadaEm` → `criada_em`, `obsResolucao` → `obs_resolucao` etc. |
| pecas | `pecas` | 23 | `ultimaEntrada` → `ultima_entrada` |
| movs | `movimentos_estoque` | 22 | sem chave estrangeira em `peca`: o histórico sobrevive à exclusão da peça |

Ajustes feitos: datas vazias (`""`) viram `NULL`; os ids de documentos antigos foram preservados; um movimento aponta para uma peça de exemplo que já não existe (mantido de propósito).

## 5. Onde cada dado estava
Tudo no banco do Artifact (nada em localStorage nem em arquivos). Foi exportado para `data/claude-artifact-export.json` e convertido em `supabase/seed.sql`.

## 6. Verificações feitas
- Migration e seed rodados em um PostgreSQL 16 de teste (duas vezes, para confirmar que o seed não duplica): 19, 6, 3, 23 e 22 registros.
- Regras de acesso testadas por nível: pendente não vê nada, leitor só lê, editor grava, só o administrador altera acessos, quem não fez login é barrado.
- Teste completo no navegador com Supabase simulado: 46 verificações.

## 7. Não verificado
- Execução contra um projeto Supabase real e contra o Cloudflare (sem acesso à internet no ambiente de montagem).
- Geração do PDF com a biblioteca jsPDF real (a biblioteca não pôde ser baixada); o restante do relatório e o CSV foram testados.
