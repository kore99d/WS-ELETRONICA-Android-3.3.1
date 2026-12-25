# WS ELETRÔNICA Android 3.3.2

Projeto Android baseado no aplicativo web offline da versão Linux 3.3.0. A interface, banco IndexedDB, tópicos, busca, calculadoras e importação/exportação são mantidos na pasta `www/`. Capacitor 6 empacota a mesma aplicação para Android e disponibiliza os plugins Filesystem e Share usados na exportação de arquivos.

## Gerar o APK sem instalar Android Studio no computador

1. Crie um repositório no GitHub.
2. Envie **todo o conteúdo desta pasta** para a branch `main` (incluindo `.github/workflows/build-apk.yml`).
3. No GitHub, abra **Actions** → **Gerar APK Android** → **Run workflow**.
4. Aguarde o workflow terminar com sucesso.
5. Abra a execução concluída e baixe o artefato `WS-ELETRONICA-3.3.2-APK`.
6. Extraia o ZIP baixado. O arquivo `app-debug.apk` é instalável em Android para testes.

O APK gerado pelo workflow é de depuração (debug), não é uma versão assinada para publicação na Play Store. Para distribuição pública, será necessário configurar uma chave de assinatura própria.

## Construção local (opcional)

Requisitos: Node.js 20, JDK 17 e Android SDK/Android Studio configurado.

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

Saída: `android/app/build/outputs/apk/debug/app-debug.apk`.

## Importação ampliada na versão 3.3.2

- Importa JSON, SQL, CSV, TXT, Markdown, HTML/HTM e PDF.
- HTML é convertido em tópicos a partir dos títulos e textos do documento.
- PDFs comuns com texto selecionável são lidos página por página pelo PDF.js incluído localmente (funciona offline); PDFs digitalizados como imagem precisam de OCR.
- PDFs exportados pelo próprio WS restauram os tópicos e mídias incorporados.
- A importação valida o conteúdo antes de oferecer a opção destrutiva de substituir o banco.

## Observações e limitações herdadas

- O banco local usa IndexedDB e permanece no dispositivo; faça backup em JSON/PDF.
- A sincronização com o PC e a busca na biblioteca remota dependem do computador ligado, da rede local e do pareamento.
- O app Linux pode pesquisar pastas do disco do PC; o Android não herda acesso irrestrito ao sistema de arquivos. No Android, a seleção/acesso a arquivos depende das permissões e APIs do próprio sistema.
- O tráfego da sincronização da versão 3.3.0 usa HTTP na rede local sem criptografia. Use apenas em rede confiável.
- Testar instalação, importação/exportação, mídia, sincronização e comportamento offline em aparelho Android real antes de considerar a versão pronta para distribuição.
