<div align="center">
  <img src="assets/AppIcon.png" width="104" alt="Ícone do YTDLP Studio">
  <h1>YTDLP Studio</h1>
  <p>Vídeos e músicas, do link para o seu Mac ou PC Windows.</p>
  <p><strong>Português</strong> · <a href="README.en.md">English</a></p>
  <p><a href="https://zainlabs-hub.web.app">ZainLabs Hub</a> · <a href="https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP/releases/latest">Baixar para macOS</a> · <a href="https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP/releases">Beta para Windows</a> · <a href="#instalação">Instalação</a> · <a href="#compilar-a-partir-do-código">Compilar</a></p>
</div>

Aplicativo desktop nativo para **macOS** (SwiftUI + AppKit) e **Windows** (WPF / .NET 10, em beta). Organiza downloads em lote do [yt-dlp](https://github.com/yt-dlp/yt-dlp) em uma interface com fundo escuro translúcido, desfoque nativo e controles Liquid Glass no macOS.

Parte do ecossistema **[ZainLabs](https://zainlabs-hub.web.app)**.

## Instalação

### macOS

1. Abra a [última release](https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP/releases/latest).
2. Baixe `YTDLP-Studio-1.2.0-macOS-arm64.pkg` e siga o instalador. Ele coloca o app em **Aplicativos**.
3. Como alternativa, baixe o `.dmg`, abra a imagem e arraste **YTDLP Studio** para **Applications**.
4. Abra **YTDLP Studio** em Aplicativos ou pelo Spotlight.

O instalador inclui **yt-dlp, FFmpeg, FFprobe e Deno**. Não é necessário instalar Python, Homebrew ou abrir um terminal para usar a versão distribuída. A versão `.zip` contém o mesmo app para instalação manual.

**Assinatura desta release:** o app tem assinatura local ad hoc; o instalador não possui certificado Developer ID e a release não é notarizada pela Apple. O macOS pode bloquear a primeira abertura. Depois de conferir a origem e o checksum, use **Ajustes do Sistema → Privacidade e Segurança → Abrir Mesmo Assim**, se a opção estiver disponível. Não desative o Gatekeeper. Organizações que exigem notarização podem impedir a execução desta versão.

### Windows (Beta)

1. Abra a [página de releases](https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP/releases) e localize a release **Windows Beta** (`windows-v1.3.0-beta.*`).
2. Baixe `YTDLP-Studio-1.3.0-beta.*-win-x64-Setup.exe` para instalação por usuário (via Inno Setup) ou `YTDLP-Studio-1.3.0-beta.*-win-x64-Portable.zip` para rodar sem instalar.
3. O pacote já inclui o app, **yt-dlp, FFmpeg, FFprobe e Deno**, sem necessidade de Python ou configuração manual.

**Assinatura desta beta:** os binários de Windows não são assinados; o Windows SmartScreen pode exibir um aviso na primeira execução. Confira `SHA256SUMS` e consulte [windows/packaging/WINDOWS_BETA.md](windows/packaging/WINDOWS_BETA.md) para detalhes e limitações.

### Requisitos

| Plataforma | Requisito |
| --- | --- |
| **macOS** | Apple Silicon (M1 ou posterior), macOS 14+ (Liquid Glass no macOS 26+; validado no macOS 27.2). Binário `arm64`. |
| **Windows (Beta)** | Windows 10 versão 22H2 (build 19045) ou Windows 11, arquitetura `x64`. |
| **Geral** | Conexão com a internet e espaço em disco para o app, ferramentas incluídas e downloads. |

## O que o app faz

- Adiciona vários links de uma vez, um por linha.
- Executa até **dois downloads simultâneos**, com fila para os próximos.
- Separa **Baixar**, **Atividade** e **Concluídos** em abas nativas.
- Mostra título, progresso, velocidade, tempo restante, cancelamento e falhas.
- Permite escolher a pasta de destino e localizar o arquivo concluído no Finder / Explorer.
- Consulta os formatos reais do primeiro link em **Formatos do link…**.
- Oferece filtros de resolução, FPS, codecs, qualidade de áudio e seleção manual por ID.
- Usa transparência escurecida e desfoque (adaptado a **Reduzir Transparência** e **Reduzir Movimento** no macOS, e backdrop nativo no Windows).

### Formatos e qualidade

| Categoria | Opções |
| --- | --- |
| Vídeo | Original, MP4, MKV, WebM, MOV, AVI, FLV, GIF |
| Áudio | Original, MP3, M4A, AAC, Opus, OGG/Vorbis, FLAC, ALAC, WAV, AIFF, MKA |
| Resolução máxima | Melhor disponível, 8K, 4K, 1440p, 1080p, 720p, 480p, 360p, 240p, 144p |
| FPS máximo | Automático, 120, 60, 50, 30, 25, 24 |
| Qualidade de áudio | VBR 0–10 e bitrates de 64 a 320 kbps |
| Codecs de vídeo da fonte | Automático, H.264/AVC, H.265/HEVC, AV1, VP9, VP8, MPEG-4, MPEG-2, Theora, ProRes |
| Codecs de áudio da fonte | Automático, AAC, Opus, Vorbis, MP3, FLAC, ALAC, PCM, AC3, EAC3, DTS |

As opções dependem do que o site fornece. Um filtro de codec **seleciona uma faixa da fonte**; ele não recodifica o vídeo. A troca de contêiner de vídeo usa remux e pode falhar se o contêiner não suportar os codecs selecionados. Áudio pode ser convertido pelo FFmpeg; escolher FLAC ou WAV não recupera qualidade perdida na origem. Bitrate não se aplica aos formatos sem perdas da mesma forma que aos formatos com perdas.

Para controle completo, use **Formatos do link…** ou o **seletor yt-dlp** em opções avançadas. Exemplos: `137+140`, `bv+ba/b`. O seletor manual substitui os filtros automáticos de resolução e codec. A tabela não inclui storyboards sem áudio/vídeo.

## Como usar

1. Na aba **Baixar**, cole um ou mais links HTTP/HTTPS, um por linha.
2. Escolha **Vídeo** ou **Áudio**, formato, qualidade e destino.
3. Abra **Codecs e opções avançadas** se precisar filtrar as faixas da fonte.
4. Clique em **Iniciar download** ou pressione **⌘ Return** (macOS).
5. Acompanhe em **Atividade**. Os arquivos finalizados aparecem em **Concluídos**.

| Atalho (macOS) | Ação |
| --- | --- |
| ⌘ N | Ir para um novo download |
| ⌘ 1 / ⌘ 2 / ⌘ 3 | Baixar / Atividade / Concluídos |
| ⌘ Return | Iniciar o lote de links |

## Dados e limites atuais

- O app não tem backend hospedado nem conta própria. As ferramentas acessam diretamente os sites dos links informados.
- A fila e o histórico são mantidos **apenas na sessão**. Fechar o app não preserva a lista; os arquivos já baixados permanecem no disco.
- Cada link é tratado como um item; expansão automática de playlists está desativada.
- A interface está em português; esta documentação também está disponível [em inglês](README.en.md).
- Conteúdos com DRM, login obrigatório, restrições regionais ou mudanças nos sites podem não funcionar. Não há integração de login/cookies na interface.
- Baixe apenas conteúdo que você possui ou tem autorização para salvar.

## Compilar a partir do código

### macOS

Requer Apple Silicon, Xcode 26 ou posterior e suas ferramentas de linha de comando.

```bash
git clone https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP.git
cd YT-DLP-DOWNLOAD-APP
bash build_mac_app.sh
open "YTDLP Studio.app"
```

O build de desenvolvimento usa as ferramentas disponíveis no `PATH`. Para esse modo, instale `yt-dlp`, `ffmpeg` e `deno`, por exemplo com `brew install yt-dlp ffmpeg deno`.

#### Build completo do instalador (macOS)

Requer também `make`, `clang`, `pkg-config`, `curl`, `tar` e as ferramentas de empacotamento do macOS. `pkg-config` pode ser instalado com `brew install pkgconf`.

```bash
bash scripts/prepare_runtime.sh
STUDIO_BUNDLE_TOOLS=1 bash build_mac_app.sh
bash scripts/package_release.sh
bash scripts/check_release.sh
```

O runtime usa versões fixadas e confere os downloads com `packaging/runtime-downloads.sha256`. FFmpeg e suas bibliotecas são compilados a partir das fontes, com vínculo estático e sem componentes GPL/nonfree. Os artefatos ficam em `dist/`: `.pkg`, `.dmg`, `.zip`, fontes de terceiros e `SHA256SUMS.txt`.

#### Verificações (macOS)

```bash
mkdir -p .build/ModuleCache
xcrun swiftc macOS/Sources/DownloadCore.swift macOS/Tests/DownloadCoreChecks.swift \
  -parse-as-library -o .build/download-checks -module-cache-path .build/ModuleCache
.build/download-checks
```

### Windows

Requer **.NET 10 SDK** (com suporte a WPF) em Windows 10/11 x64. Consulte [windows/packaging/SOURCE_BUILD.md](windows/packaging/SOURCE_BUILD.md) para detalhes completos.

```powershell
dotnet build windows/YTDLPStudio/YTDLPStudio.csproj -c Release
dotnet run --project windows/YTDLPStudio.Tests/YTDLPStudio.Tests.csproj -c Release
```

Para preparar o runtime e empacotar o instalador (`Setup.exe` via Inno Setup e `Portable.zip`):

```powershell
powershell -ExecutionPolicy Bypass -File scripts/windows/prepare-runtime.ps1
powershell -ExecutionPolicy Bypass -File scripts/windows/package.ps1
powershell -ExecutionPolicy Bypass -File scripts/windows/test-distribution.ps1
```

## Estrutura

```text
macOS/Sources/          App macOS (SwiftUI/AppKit) e núcleo de downloads
macOS/Tests/            Verificações dos comandos e da fila (macOS)
windows/YTDLPStudio/    App Windows nativo em WPF (.NET 10)
windows/YTDLPStudio.Tests/ Testes do núcleo Windows
windows/packaging/      Configuração Inno Setup (.iss), lockfile e docs Windows
assets/                 Ícone do aplicativo
packaging/              Configuração e conteúdo do instalador macOS
scripts/                Runtime portátil, empacotamento e verificação (macOS e Windows)
build_mac_app.sh        Compilação do .app para macOS
```

## Licença

O código-fonte original do YTDLP Studio é disponibilizado sob a licença MIT; consulte o arquivo [LICENSE](LICENSE). Essa licença cobre o código e a documentação próprios do projeto. Os componentes de terceiros incluídos nas versões distribuídas continuam sujeitos às licenças e aos avisos próprios descritos em [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) e [windows/packaging/THIRD_PARTY_NOTICES.md](windows/packaging/THIRD_PARTY_NOTICES.md).

## Terceiros e créditos

O app usa [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org), [Deno](https://deno.com), LAME e bibliotecas Xiph. Design desenvolvido com referências das Human Interface Guidelines da Apple. Este projeto é independente e não é afiliado à Apple, Microsoft nem ao projeto yt-dlp.
