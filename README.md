<div align="center">

<img src="https://github.com/arcanosatan666/Bar-6/blob/1f32058f857ef3a8db40079d98b663f280930091/arte-divulgacao-1024x500.png" width="128" alt="Ícone do Barra de Status: barra de status estilo iOS 27 com sinal, Wi-Fi e bateria"/>

# Barra de Status

**Barra de status personalizada para Android com o visual do iOS 27, HyperOS 4, One UI 9 e Realme UI.**
Relógio com segundos e milissegundos, bateria, sinal de 2 chips, 4G/5G, ícones de notificação e ocultar a barra original com Shizuku. Sem anúncios, sem internet.

![Android 8+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Shizuku](https://img.shields.io/badge/Shizuku-Android%2011--17-AF52DE)
![Java](https://img.shields.io/badge/Java-sem%20depend%C3%AAncias-ED8B00?logo=openjdk&logoColor=white)
![Sem internet](https://img.shields.io/badge/internet-n%C3%A3o%20usa-success)
![Sem anúncios](https://img.shields.io/badge/an%C3%BAncios-zero-success)
![Idiomas](https://img.shields.io/badge/idiomas-12-blue)
![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0-lightgrey)

[English](README.en.md) · [Recursos](#recursos) · [Instalação](#instalação) · [Shizuku](#ocultar-a-barra-original-com-shizuku) · [Perguntas frequentes](#perguntas-frequentes) · [Privacidade](PRIVACY.md)

</div>

---

## O que é

O **Barra de Status** é um app Android de personalização que desenha, por cima da barra de status original, uma réplica fiel das barras do **iPhone (iOS 27)**, **Xiaomi (HyperOS 4)**, **Samsung (One UI 9)** e **Realme (Realme UI)**. Funciona em qualquer celular Android, não precisa de root e lê tudo do próprio sistema.

Procurando uma **barra de status iOS para Android**, **status bar iPhone**, **status bar customizada**, **ocultar a barra de status com Shizuku** ou **ícones de notificação na barra**? É para isso que ele serve.

## Recursos

**Visual**
- 4 estilos: iOS 27, HyperOS 4, One UI 9 e Realme UI, com ícones desenhados para ficarem idênticos aos originais
- Tema automático, claro ou escuro, que se adapta ao fundo da tela
- Fundo sólido, **Liquid Glass** ou transparente, com cor e opacidade ajustáveis
- Use sua própria fonte (importe um `.ttf` ou `.otf`), inclusive para o número dentro da bateria
- Tamanho, posição e espaçamento ajustáveis por ícone, adaptado à DPI e à rotação da tela

**Relógio e bateria**
- 24h, segundos, **milissegundos**, data, dia da semana e nome personalizado
- Bateria com porcentagem, carregando, economia de bateria (amarela) e temperatura

**Rede e status**
- Sinal de **1 ou 2 chips** (dual SIM), 4G, LTE, 5G, 5G+, H+, velocidade de rede
- Wi-Fi, VPN, modo avião, Não Perturbe, silencioso, alarme, Bluetooth, NFC, ponto de acesso
- Pontos de privacidade de câmera e microfone

**Ícones de notificação**
- Mostrar ou ocultar, **tamanho**, **espaço entre ícones**, **quantidade máxima** e espaço extra
- **Ocultar ícones de apps específicos**
- Ícones monocromáticos nas marcas Android

**Barra original**
- **Ocultar a barra original** com Shizuku (root ou ADB) ou root direto, com plano B automático
- Escolha o que esconder: ícones do sistema, relógio e ícones de notificação

**Geral**
- 12 idiomas, termos de uso e política de privacidade dentro do app
- Java puro, sem bibliotecas externas

## Instalação

1. Baixe o APK em **Releases** e instale.
2. Abra o app e conceda as permissões em **Permissões**:

| Permissão | Para quê |
|---|---|
| Sobreposição de tela | desenhar a barra |
| Acesso às notificações | mostrar os ícones (o conteúdo nunca é lido) |
| Telefone | nível de sinal, tipo de rede e quantidade de chips |
| Acessibilidade | tela de bloqueio, central de controle e cor do fundo |
| Shizuku | ocultar a barra original (opcional) |

3. Toque em **Ativar barra**.

> **Android 13 ou superior, instalado por APK:** se Acessibilidade ou Acesso às notificações estiverem bloqueados, vá em *Configurações > Apps > Barra de Status*, toque nos três pontos e escolha **Permitir configurações restritas**.

## Ocultar a barra original com Shizuku

Sem o Shizuku, a barra do app cobre a original com um fundo sólido (funciona em qualquer celular). Com ele, a original some de verdade.

1. Instale o [Shizuku](https://shizuku.rikka.app/) e inicie o serviço (Depuração sem fio no Android 11+, ou root).
2. No app, ligue **Ocultar a barra original (Shizuku ou root)** e toque em **Permitir** no pedido do Shizuku.
3. Se você negou antes, toque no texto de status ou em **Abrir o Shizuku** e libere o app em *Apps autorizados*.

Como funciona:
- A barra original só fica oculta **enquanto a barra do app está ligada**; ao desativar, ela volta na hora.
- Com Shizuku via **root**, volta a ocultar sozinha após reiniciar. Com **ADB**, inicie o Shizuku de novo após reiniciar e o app reaplica sozinho.
- Sem Shizuku, tenta root direto (`su`); sem root, usa o fundo sólido.
- Antes de desinstalar, desligue a opção (ou reinicie o celular depois).

## Perguntas frequentes

**Precisa de root?** Não. Root e Shizuku só servem para esconder a barra original.

**Funciona em qual Android?** O app roda do Android 8.0 em diante. A ocultação via Shizuku foi feita para Android 11 a 17.

**Funciona em Xiaomi, Samsung, Realme, Motorola, Pixel?** Em qualquer marca. Em algumas interfaces o sistema pode ignorar a ocultação da barra original; nesse caso o fundo sólido cobre.

**Coleta dados ou usa internet?** Não. Não há permissão de internet, anúncios nem rastreadores. Veja a [política de privacidade](PRIVACY.md).

**Por que pede Acessibilidade?** Só para detectar a tela de bloqueio e a central de controle e adaptar a cor ao fundo. Nenhum conteúdo da tela é lido ou salvo.

**É oficial da Apple, Xiaomi, Samsung ou Realme?** Não. É um app independente, sem afiliação.

## Compilar

Java sem dependências, `minSdk 26`, `compileSdk 30`. Abra a pasta no AIDE ou Android Studio, ou use `aapt`, `javac -source 8`, `dx`/`d8`, `zipalign` e `apksigner` com o `android.jar` da API 30.

| Arquivo | Função |
|---|---|
| `App.java` | inicia o Shizuku em todo início de processo |
| `ShizukuHide.java` | ocultar e restaurar a barra original (Shizuku, root, plano B) |
| `OverlayService.java` | serviço que mostra a barra |
| `StatusAccessibility.java` | tela de bloqueio e cor do fundo |
| `NotificationListener.java` | ícones de notificação e apps ocultos |
| `BarView.java` | desenho da barra de cada marca |
| `MainActivity.java` | configurações |
| `I18n.java` | idiomas e textos legais |

## Licenças e marcas

iOS, iPhone, HyperOS, Xiaomi, One UI, Samsung, Realme e Realme UI pertencem aos seus donos. App independente e sem afiliação.
Inclui a API do [Shizuku](https://github.com/RikkaApps/Shizuku-API) (Apache 2.0) e a fonte Inter (SIL OFL 1.1). Veja [`NOTICE.txt`](NOTICE.txt).

<sub>Palavras-chave: barra de status iOS Android, status bar iPhone Android, iOS 27 status bar, HyperOS status bar, One UI status bar, Realme UI status bar, customizar barra de status, Shizuku ocultar barra de status, ícones de notificação, dual SIM, Liquid Glass, overlay.</sub>
