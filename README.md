# Apks-att-realease — Central de Atualizações APK

Repositório privado centralizando os **APKs** publicados via **GitHub Releases** para atualização prática no **Galaxy Tab S10 Ultra** e **Galaxy S25** usando o **Obtainium** (ou atualizadores embutidos nos apps).

> **Segurança:** chaves de assinatura (`.jks` / `.keystore`) e binários `.apk` **nunca** entram no histórico do Git — apenas como assets anexados nas Releases.

## Apps Publicados

| App | Versão | Package ID | Tag mais recente | Regex do APK (Obtainium) | Regex do Título (Obtainium) |
| --- | --- | --- | --- | --- | --- |
| **InkUp Studio** | `1.2.0` (`versionCode 5`) | `com.inkup.studio` | `inkup-studio-v1.2.0` | `^InkUp-Studio\.apk$` | `^InkUp Studio` |
| **VeloClip** | `1.0.1` (`versionCode 2`) | `com.veloclip.downloader` | `veloclip-v1.0.1` | `^VeloClip-arm64-v8a\.apk$` | `^VeloClip` |

*(No **InkUp Studio v1.2.0+**, há atualizador interno direto no app com popup e barra de progresso — não precisa do Obtainium! Para aparelhos 32-bit antigos no VeloClip, use o asset `VeloClip-armeabi-v7a.apk`.)*

## Como configurar no Obtainium (feito uma única vez)

Como este repositório é **privado**, siga os 3 passos abaixo no seu Tab S10 Ultra / Galaxy S25:

1. **Criar um token somente leitura no GitHub:**
   - Acesse **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
   - Em **Repository access**, selecione **Only select repositories** e marque apenas `Apks-att-realease`.
   - Em **Permissions → Repository permissions**, marque **Contents: Read-only**.
2. **Colar o token no Obtainium:**
   - Abra o **Obtainium → Configurações → GitHub Personal Access Token** e cole o token gerado.
3. **Adicionar cada app:**
   - Toque em **Adicionar App** e informe a URL: `https://github.com/michelldufs/Apks-att-realease`
   - Ative **Fallback to older releases** (*Tentar versões anteriores*).
   - Preencha o filtro de APK (**APK filter RegEx**) e o filtro de título (**Include release titles matching RegEx** / **Filter release titles by RegEx**) exatamente como na tabela acima.

Depois disso, sempre que uma nova Release for publicada, o Obtainium detecta e oferece o botão **Atualizar** (mantendo seus dados intactos).

## Padrão para novos apps (jogos arcade, xadrez e futuros)

Cada novo app usa este mesmo repositório sem interferir nos demais:

- **Tag:** `<app-slug>-v<versionName>` (ex.: `xadrez-v1.0.0`, `arcade-pack-v1.2.0`)
- **Título da Release:** `<Nome do App> v<versionName>`
- **Nome do asset APK:** fixo e único por app (`<NomeDoApp>.apk`) para facilitar o filtro regex no Obtainium
- **Assinatura:** manter sempre a mesma chave `.jks` de cada app e incrementar o `versionCode` a cada atualização
- **Chaves:** manter fora do repositório (`.gitignore` já bloqueia `*.jks`, `*.keystore`, `*.apk` e `*.aab`)
