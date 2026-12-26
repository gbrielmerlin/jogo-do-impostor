# Jogo do Impostor

Jogo de dedução social em português e inglês (seletor PT/EN na tela inicial) para jogar com amigos passando um único celular Android. Todos recebem a mesma palavra secreta, menos o impostor, que precisa descobrir qual é.

## Instalar

1. No celular, abra a página de [Releases](../../releases/latest) e baixe o arquivo `.apk`.
2. Abra o arquivo e permita "instalar apps desconhecidos" para o navegador, se o Android pedir.
3. Para atualizar, baixe o `.apk` da versão mais nova e instale por cima.

## Como a versão é atualizada

A cada push na branch `main`, o workflow `.github/workflows/release.yml`:

- gera o APK assinado com a versão `1.0.<número da execução>`;
- cria a tag `v1.0.N` e publica uma release com o APK.

Também dá para rodar manualmente em **Actions → Build e Release do APK → Run workflow**.

O jogo fica em `app/src/main/assets/index.html`; para mudar palavras ou categorias, edite esse arquivo e faça push.

### Secrets necessários

`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD` — a chave que assina o app. Use sempre a mesma chave; se ela mudar, o Android não deixa atualizar por cima.
