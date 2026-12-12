# JoyHub

App para Windows que reconhece controles (DualShock 4, DualSense, Pro Controller, Xbox e genéricos) e os entrega aos jogos como controle de Xbox 360, ou como DualShock 4 no caso dos controles Sony.

## [Baixar o instalador](https://github.com/kiramomochi/JoyHub/releases/latest/download/JoyHub-Setup-1.0.6.exe)

![Todos os controles na tela principal](capturas/01-hub.png)

## O que faz

- Mostra cada controle no formato dele, reagindo ao vivo: botões, analógicos, gatilhos, touchpad, giroscópio, vibração e luz.
- Ícone perto do relógio com bateria, tipo de conexão e troca de ordem dos players.
- Botão "Identificar controle", com uma vibração curta e forte: dá para clicar várias vezes e chamar o jogador.
- Na tela principal, cada controle mostra conexão e bateria, com ícones para identificar e desligar (os conectados por Bluetooth).
- Com dois controles, um botão no meio (ou arrastar um para o lado) inverte os players.
- DualShock 4 e DualSense: com o cabo ligado, você escolhe se os comandos passam por ele ou pelo Bluetooth. Ligar ou tirar o cabo não troca o controle que o jogo vê.
- Tema claro ou escuro em um clique.

## Telas

### Cada controle no formato dele

Quatro controles conectados, no tema claro.

![Quatro controles no tema claro](capturas/02-hub-claro.png)

### Página do controle

Botões, gatilhos e touchpad respondem em tempo real.

![Página do DualShock 4](capturas/03-dualshock4.png)

### Ajustes por controle

Cor e brilho da luz, vibração, zonas mortas e sensibilidade dos gatilhos.

![Ajustes do DualShock 4](capturas/04-ajustes-do-controle.png)

### Perto do relógio

<img src="capturas/05-bandeja.png" alt="Painel da bandeja com os players" width="376">

### Ajustes do app

![Ajustes do JoyHub](capturas/06-ajustes.png)

## Instalar

Requer Windows 10 ou 11 de 64 bits. Rode o instalador. Se faltarem, ele instala pelo winget:

- .NET Desktop Runtime 8
- [ViGEmBus](https://github.com/nefarius/ViGEmBus), que cria o controle que os jogos veem
- [HidHide](https://github.com/nefarius/HidHide), que esconde o controle original (pede reiniciar o PC)

O instalador não tem assinatura digital, então o Windows pode mostrar o aviso do SmartScreen. Para continuar, clique em **Mais informações** e em **Executar assim mesmo**.

## Componentes de terceiros

[SDL](https://github.com/libsdl-org/SDL) (zlib), [SDL3-CS](https://github.com/ppy/SDL3-CS) (MIT), [ViGEm.NET](https://github.com/nefarius/ViGEm.NET) (MIT), [Nefarius.Drivers.HidHide](https://github.com/nefarius/Nefarius.Drivers.HidHide) (MIT) e [Windows Community Toolkit](https://github.com/CommunityToolkit/WindowsCommunityToolkit) (MIT).

Projeto independente, sem vínculo com Sony, Nintendo, Microsoft ou Valve. Os nomes dos controles pertencem aos respectivos donos.
