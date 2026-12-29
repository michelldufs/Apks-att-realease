# Apks-att-realease — Central de Atualizações APK

Repositório **público** (somente APKs nas Releases, sem código-fonte nem chaves de assinatura) centralizando atualizações diretas para **Galaxy Tab S10 Ultra**, **Galaxy S25** e aparelhos da família.

> **Segurança:** chaves de assinatura (`.jks` / `.keystore`) e binários `.apk` **nunca** entram no histórico do Git — apenas como assets anexados nas Releases.

## Apps Publicados

| App | Versão | Package ID | Tag mais recente | Regex do APK (Obtainium) | Regex do Título (Obtainium) |
| --- | --- | --- | --- | --- | --- |
| **InkUp Studio** | `1.3.0` (`versionCode 8`) | `com.inkup.studio` | `inkup-studio-v1.3.0` | `^InkUp-Studio\.apk$` | `^InkUp Studio` |
| **VeloClip** | `1.0.1` (`versionCode 2`) | `com.veloclip.downloader` | `veloclip-v1.0.1` | `^VeloClip-arm64-v8a\.apk$` | `^VeloClip` |
| **Arcade Clássico** | `2.10.0` (`versionCode 15`) | `com.arcade.triplo` | `arcade-classico-v2.10.0` | `^Arcade-Classico\.apk$` | `^Arcade Clássico` |
| **Xadrez 3D** | `1.1.0` (`versionCode 2`) | `com.arcade.xadrez3d` | `xadrez-3d-v1.1.0` | `^Xadrez-3D\.apk$` | `^Xadrez 3D` |

*(No **InkUp Studio v1.2.0+**, há atualizador interno direto no app com popup e barra de progresso — **zero token**, sem precisar do Obtainium! Na **v1.2.1+**, a consulta e o download usam diretamente a CDN pública do GitHub via `apps.json` e `releases/download/...`, evitando limites de taxa. Para aparelhos 32-bit antigos no VeloClip, use o asset `VeloClip-armeabi-v7a.apk`.)*

## Atualização opcional via Obtainium

Como este repositório é **público**, **não precisa de token**:

1. Abra o **Obtainium → Adicionar App** e informe: `https://github.com/michelldufs/Apks-att-realease`
2. Ative **Fallback to older releases** (*Tentar versões anteriores*).
3. Preencha o filtro de APK (**APK filter RegEx**) e o filtro de título (**Include release titles matching RegEx**) conforme a tabela acima.

Depois disso, sempre que uma nova Release for publicada, o app (ou o Obtainium) detecta e oferece o botão **Atualizar** mantendo todos os dados locais intactos.

## Padrão para novos apps (jogos arcade, xadrez e futuros)

Cada novo app usa este mesmo repositório sem interferir nos demais:

- **Tag:** `<app-slug>-v<versionName>` (ex.: `xadrez-v1.0.0`, `arcade-pack-v1.2.0`)
- **Título da Release:** `<Nome do App> v<versionName>`
- **Nome do asset APK:** fixo e único por app (`<NomeDoApp>.apk`) para facilitar o filtro regex no Obtainium
- **Assinatura:** manter sempre a mesma chave `.jks` de cada app e incrementar o `versionCode` a cada atualização
- **Chaves:** manter fora do repositório (`.gitignore` já bloqueia `*.jks`, `*.keystore`, `*.apk` e `*.aab`)
