# JoyHub

**Seus controles, prontos para jogar.** App para Windows que traduz seus controles como controles de Xbox 360 (funciona como controle nativo) e configura ordem de players e configurações individuais de cada modelo de controle.

**Configure cada controle como quiser:**
Se o controle reconhecer nativamente seu controle ex **Dualshock 4** mas não o segundo **Controle genérico** ele mantem o DS4 e traduz apenas o controle genérico.

Você também pode escolher como cada controle se conecta ex: Um controle via bluetooth e outro via cabo, tudo funciona em conjunto.

## [Baixar o instalador](https://github.com/kiramomochi/JoyHub/releases/latest/download/JoyHub-Setup-1.0.6.exe)

![JoyHub em uso: status, identificar, troca de players, tema, luz e painel da bandeja](capturas/demo.webp)

[Baixar o vídeo em 1080p, 60 fps (5 MB)](https://github.com/kiramomochi/JoyHub/raw/main/capturas/joyhub-demo.mp4)

## Cada controle no formato dele

Botões, analógicos, gatilhos, touchpad e giroscópio reagem na hora. Com dois controles, o botão do meio (ou arrastar um para o lado) inverte os players.

![Tela principal com DualShock 4 e Pro Controller](capturas/01-tela-principal.png)

## Status sempre à vista

Tradução ligada ou pausada, conexão e bateria. Ao lado, os ícones para identificar o controle (uma vibração curta e forte) e para desligar os que estão por Bluetooth.

![Barra de status: traduzindo e pausada](capturas/03-status.png)

## Tema claro ou escuro

Um clique no topo da janela.

![O JoyHub nos temas escuro e claro](capturas/02-temas.png)

## Página do controle

![Página do DualShock 4 com a luz ciano](capturas/04-dualshock4.png)

## Ajustes por controle

Cor e brilho da luz, vibração, zonas mortas e gatilhos. No DualShock 4, com o cabo ligado, você escolhe se os comandos passam por ele ou pelo Bluetooth.

![Ajustes do DualShock 4: luz, vibração, analógicos e gatilhos](capturas/05-ajustes.png)

## Ao lado do relógio

![Painel da bandeja nos temas escuro e claro](capturas/06-bandeja.png)

## Instalar

Requer Windows 10 ou 11 de 64 bits. Rode o instalador. Se faltarem, ele instala pelo winget:

- .NET Desktop Runtime 8
- [ViGEmBus](https://github.com/nefarius/ViGEmBus), que cria o controle que os jogos veem
- [HidHide](https://github.com/nefarius/HidHide), que esconde o controle original (pede reiniciar o PC)

O instalador não tem assinatura digital, então o Windows pode mostrar o aviso do SmartScreen. Para continuar, clique em **Mais informações** e em **Executar assim mesmo**.

Também reconhece DualSense, controles de Xbox e genéricos.

## Componentes de terceiros

[SDL](https://github.com/libsdl-org/SDL) (zlib), [SDL3-CS](https://github.com/ppy/SDL3-CS) (MIT), [ViGEm.NET](https://github.com/nefarius/ViGEm.NET) (MIT), [Nefarius.Drivers.HidHide](https://github.com/nefarius/Nefarius.Drivers.HidHide) (MIT) e [Windows Community Toolkit](https://github.com/CommunityToolkit/WindowsCommunityToolkit) (MIT).

Projeto independente, sem vínculo com Sony, Nintendo, Microsoft ou Valve. Os nomes dos controles pertencem aos respectivos donos.
