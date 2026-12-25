# DIRETRIZES — WS ELETRONICA v3.3.2  (gerado em 2026-12-25)

> Para continuar em OUTRO CHAT: anexe este arquivo + o último `ws-eletronica_*_all.deb` (ou a pasta do projeto) e cole o "PROMPT DE CONTINUIDADE" no final.
> **Regra do usuário:** a cada nova versão, gerar um novo arquivo `DIRETRIZES_WS_ELETRONICA_vX.Y.Z.md` (atualizando histórico, pendências e decisões) junto com o .deb e o projeto Android.

## 1. Objetivo do app (pedido do usuário)
Programa "WS ELETRONICA" de **banco de dados de eletrônica**, com versão **.deb (Linux Mint)** e **APK Android**:
- Importar/exportar banco de dados, incluindo **PDF**.
- O usuário **adiciona e exclui tópicos** quando quiser.
- **Busca precisa**, com resultados exibidos ao usuário.
- Banco aceita **texto, imagem e vídeo**.
- **Calculadora de resistores** (cores + **SMD**), **transistores diversos**, **MOSFETs** e **componentes de placas controladoras de autopropelidos** (hoverboard, patinete, bike elétrica).
- Idioma: português do Brasil.

## 2. Arquitetura (uma base de código para .deb e APK)
- `www/index.html` único e offline: `<script id=core>` (lógica pura: busca, resistores/SMD, parsers SQL/CSV/TXT, base de dados inicial `SEEDS`) + `<script id=ui>` (interface, IndexedDB, exportação, PDF).
- Banco: **IndexedDB** `wse` v1 → stores `topics` (id, title, cat, tags[], text, media[{id,name,mime}], seed, created, updated), `media` ({id, topicId, name, mime, blob}, índice `topic`), `meta` ({k:'deleted', v:[ids seed excluídos]}).
- Tópicos iniciais têm id `seed-…`; ao excluir um, o id vai para `meta.deleted` (não volta sozinho; "Sobre → Restaurar" traz de volta). Novas versões adicionam seeds novos sem sobrescrever edições do usuário.
- Busca (`runSearch`): texto sem acento/maiúsculas; **modo Exato** (todos os termos) e **Amplo** (qualquer termo); `"frase exata"`, `-excluir`; códigos de peça casam sem hífen (irf-3205 = irf3205); pontuação: título > tags > categoria > texto; destaque (`<mark>`) e trecho.
- Exportação: JSON (completo, mídia em base64), SQL (SQLite: tabelas `topics`/`media`), CSV, TXT (`### Título` / `Categoria:` / `Tags:`), **PDF** (gerador próprio, Helvetica/WinAnsi, imagens JPEG; dados completos embutidos entre `%WSE-DATA-BEGIN`/`%WSE-DATA-END` em base64 → **PDF do app é reimportável**). PDFs de terceiros NÃO são importáveis (não há extração de texto).
- Linux: `/usr/bin/ws-eletronica` (python3) serve `/usr/share/ws-eletronica/www` em `127.0.0.1:47831` (origem fixa = dados persistem), abre janela WebKit2GTK se existir, senão Chromium `--app`, senão navegador padrão. Endpoint `POST /__save` (cabeçalho `X-WSE:1`) grava exportações em `~/Downloads/WS-ELETRONICA/`.
- Android: Capacitor 6 (`appId br.ws.eletronica`), plugins Filesystem + Share (exporta para `Documentos/WS-ELETRONICA/`). APK debug gerado via GitHub Actions (`.github/workflows/build-apk.yml`), pois o chat não tem Android SDK.

## 3. Como gerar os pacotes
- .deb: árvore `deb/` (DEBIAN/control, usr/bin, usr/share/ws-eletronica/www…) → `dpkg-deb --build --root-owner-group deb ws-eletronica_X.Y.Z_all.deb`. Atualize `Version:` em `DEBIAN/control` e `APP_VERSION` em `core.js`.
- APK: copiar `www/index.html` para `android/ws-eletronica-android/www/`, subir no GitHub e rodar o workflow (veja `LEIA-ME.md`).

## 4. Histórico de versões
- **3.3.2 (2026-12-25)** — Preparado o projeto Android Capacitor 6 a partir do `www/` contido no pacote `.deb` 3.3.0. Incluídos `package.json`, configuração `br.ws.eletronica`, plugins Filesystem/Share, documentação e workflow GitHub Actions para gerar APK debug como artefato. Nenhuma funcionalidade do banco web foi removida. O APK não foi compilado neste ambiente por ausência do Android SDK/Gradle; é necessário executar o workflow no GitHub ou compilar localmente.
- **3.3.0 (2026-12-25)** — Acrescentada pesquisa remota da biblioteca do PC pelo celular pareado. Pastas adicionadas na aba **Pastas** são explicitamente compartilhadas; remover uma pasta da lista também revoga seu compartilhamento (sem apagar arquivos). O PC persiste a lista em `~/.local/share/ws-eletronica/sync/shared-roots.json`. A busca remota (`/sync/library/search`) percorre as pastas autorizadas e encontra imagens, vídeos e documentos por nome/caminho; também pesquisa conteúdo de TXT, MD, CSV, LOG, JSON, XML, HTML, RTF, DOCX e PDF (PDF depende de `pdftotext`, pacote `poppler-utils`). Resultados permitem abrir imagens, reproduzir vídeos com suporte a Range e abrir documentos no navegador. Requer pareamento; endpoints de busca/arquivo validam token individual do dispositivo. Pastas ocultas, `.git`, `node_modules` e `__pycache__` são ignoradas. Limite de 300 resultados por consulta. A pesquisa percorre a árvore a cada consulta; bibliotecas muito grandes podem demorar e uma futura versão deve implementar índice persistente incremental. OCR em imagens, indexação de conteúdo de vídeos e formatos binários como DOC antigo ainda não estão incluídos. Testes: compilação Python, sintaxe JavaScript dos módulos e busca por nome/conteúdo em pasta temporária.
- **3.2.0 (2026-12-25)** — Mantida a regra: só acrescentar. Adicionada aba **📱 Celular** e sincronização PC ↔ celular pela rede local, com o celular usando o MESMO app como **PWA** (manifest, service worker, ícones 192/512; páginas servidas em `http://IP-DO-PC:47832/`). Sincronização nos dois sentidos (tópicos + mídias), por hash de conteúdo + `updated` (última edição vence); exclusões detectadas comparando com a base da última sincronização (`localStorage wse.sync.base`); pausa automática se muitos tópicos forem apagados de uma vez. Servidor: armazenamento em `~/.local/share/ws-eletronica/sync/` (topics.json, devices.json, net.json, media/). Segurança: acesso de rede DESLIGADO por padrão; ao ativar, escuta em 0.0.0.0:47832 somente rotas `/sync/*` e arquivos do PWA; pareamento por PIN de 6 dígitos (troca a cada pareamento, bloqueio de 1 min após 5 erros) que gera token por celular (removível na aba). Tráfego em HTTP puro (sem criptografia): usar só em rede de confiança. Limitação: instalação/offline como PWA no Chrome Android exige a flag `unsafely-treat-insecure-origin-as-secure` com a origem do PC (contexto não seguro). Testes: servidor + algoritmo de sync testados de ponta a ponta com node (dois dispositivos simulados).
- **3.1.0 (2026-12-13)** — **Regra do usuário: não mudar nem excluir nada da interface/banco; só acrescentar.** Adicionada aba **📁 Pastas**: o usuário informa o caminho de uma pasta de vídeos/imagens (com subpastas) e busca por nome de arquivo, pasta/subpasta e extensão, usando o mesmo motor de busca do banco (`runSearch`); filtros imagens/vídeos, por pasta, ordenação; miniaturas, visualizador, "Abrir no sistema"/"Mostrar pasta" (xdg-open); aviso discreto na aba Banco com a contagem de arquivos das pastas que combinam. Caminhos salvos em `localStorage` (`wse.pastas`) e relidos ao abrir o app. Busca é por NOME/caminho, não por conteúdo da imagem/vídeo. Interface testada em navegador (versão de teste, via "Escolher pasta"); endpoints do launcher testados com curl.
  - Launcher: novos endpoints `GET /__token`, `/__scan?t&path`, `/__file?t&r&p` (com Range, para vídeos) e `POST /__open`; exigem token aleatório + Host 127.0.0.1/localhost; só servem imagem/vídeo dentro de pastas já escaneadas.
- **3.0.0 (2026-12-12)** — Reescrita completa nesta base: banco com texto/imagem/vídeo, CRUD de tópicos, busca precisa, calculadoras (resistor por cores nos 2 sentidos com 4/5/6 faixas; resistor SMD 3/4 dígitos, EIA-96, notação R; Ohm/potência; resistor de LED; divisor; perda de MOSFET; bateria Li-ion por S), ~62 tópicos iniciais (28 BJTs, 20 MOSFETs, controladoras de hoverboard/patinete, Hall, drivers IR2101/IR2104, reguladores, PC817, MPU6050, shunt, baterias, SMD), importar/exportar JSON/SQL/CSV/TXT/PDF, .deb + projeto Android.
- Versões anteriores do usuário (2.1.0 .deb, 2.5.0 APK, 2.7.0 .deb) NÃO estavam disponíveis ao construir a 3.0.0: o conteúdo delas não foi migrado automaticamente. Para trazê-lo: exportar o banco antigo (JSON/SQL/CSV/TXT) e usar Importar na 3.0.0, ou enviar os arquivos antigos para o próximo chat.

## 5. Pendências / próximos passos sugeridos
00. (3.3.2) Executar o workflow GitHub Actions e instalar o APK em Android real; testar banco offline, importação/exportação, anexos de mídia, sincronização/pareamento e responsividade.
00. (3.3.0) Testar em PC Linux Mint + celular Android reais, pareamento, busca, visualização de fotos, reprodução de vídeos grandes e PDFs. Para busca no texto de PDFs, instalar `sudo apt install poppler-utils`.
01. (3.3.0) Criar índice persistente incremental para bibliotecas grandes (a busca atual percorre as pastas a cada consulta); acrescentar OCR opcional para imagens e indexação de legendas/metadados de vídeos.
02. (3.2.0) Testar no celular real (Chrome Android): pareamento, sincronização, instalação como app. Possíveis melhorias: QR code com o endereço, HTTPS com certificado próprio, limite de tamanho para mídias grandes no celular.
03. (3.1.0) Testar no Linux Mint real a aba Pastas: vídeos na janela WebKit2 (depende do GStreamer; mkv/avi podem não tocar — usar "Abrir no sistema"). Não existe busca por conteúdo de imagem/vídeo (só nome/pasta).
04. Migrar conteúdo das versões 2.x (banco, varreduras e PDF de defeitos de geladeiras, máquinas de lavar, TVs, hoverboards, patinetes etc.) — pedidos anteriores do usuário.
05. Busca por voz offline em português (pedido da v2.5.0; o pacote de voz offline do Android depende de Vosk/engine nativo — não incluso na 3.0.0).
06. Mais componentes: tiristores/TRIACs, diodos, reguladores SMD, CIs de controle de motor, pinagens de MCUs (GD32/STM32) e mais marcações SMD.
07. Imagens explicativas/pinagens (hoje o usuário pode anexar imagens a qualquer tópico).
08. Testar a janela WebKit2 no Linux Mint real (criada sem possibilidade de teste gráfico no chat); se falhar, o launcher cai para Chromium/navegador.
09. Ícone Android próprio (hoje usa o padrão do Capacitor).

## 6. Observações de qualidade
- Valores dos componentes são típicos/de referência e cada tópico avisa para conferir o datasheet; revisar/ampliar com fontes confiáveis.
- Marcações SMD de transistores variam por fabricante.
- Testes feitos no chat: lógica de busca, resistor/SMD, SQL/CSV/TXT (ida e volta) e PDF (aberto por leitor real e reimportado). A interface gráfica não foi testada em navegador/aparelho reais.

## 7. PROMPT DE CONTINUIDADE (cole no novo chat)
"Continue o projeto WS ELETRONICA (versão atual: 3.3.2) seguindo o arquivo de DIRETRIZES anexo. Mantenha .deb para Linux Mint + projeto Android (APK via GitHub Actions), banco com texto/imagem/vídeo, CRUD de tópicos, busca precisa, importar/exportar (JSON/SQL/CSV/TXT/PDF), calculadoras de resistor/SMD e componentes de autopropelidos. Ao terminar, gere a próxima versão, o .deb, o zip do projeto Android e um novo arquivo DIRETRIZES atualizado. Meu pedido desta vez: …"


## Atualização 3.3.2 — Importação Android ampliada

- Corrigido seletor para incluir HTML/HTM e formatos de backup.
- Adicionada importação de HTML com extração de títulos e conteúdo.
- Adicionado PDF.js local para ler PDFs comuns com texto selecionável, inclusive offline.
- PDFs próprios continuam restaurando dados e mídias embutidos.
- Mensagens de erro mais claras e validação antes de substituir o banco existente.
- Formatos aceitos: JSON, SQL, CSV, TXT, MD, HTML, HTM e PDF.
- Limitação: PDFs compostos apenas por imagens exigem OCR; nenhum OCR automático foi incluído nesta versão.
