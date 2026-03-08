# Assignment 1 - Building a System Info App 
**Course:** Desenvolvimento de Aplicações Móveis (DAM)  
**Student(s):** Matilde Gonçalves (51706)  
**Date:** 08/03/2026  
**Repository URL:** ` https://github.com/MattGon13/System-Info-App-DAM.git`

## 1. Introduction
Este trabalho tinha como objetivo criar uma aplicação que mostrasse informação sobre o dispositivo onde ela corresse num MultiLine Text Widget através da framework do Android (`android.os.Build`). Com isto, era suposto aprender como utilizar a framework `android.os.Build`, aceder e modificar componentes do layout (neste caso o MultiLine Widget) e praticar a nossa capacidade de realizar aplicações no ambiente Android Studio.

## 2. System Overview
A aplicação consiste num único ecrã que exibe num MultiLine Text Widget algumas informações sobre a build atual extraída das propriedades do sistema como o fabricante, o modelo, a marca, tipo, utilizador, base, incremental, SDK, versão de código e display.

## 3. Architecture and Design
* **Interface Gráfica:** Desenhada através de um `ConstraintLayout` para garantir flexibilidade e responsividade.
* **Lógica:** Foi desenvolvida no ficheiro `MainActivity.kt` na função `onCreate`, de modo a que as informações aparecessem logo no ecrã .

## 4. Implementation
A solução foi desenvolvida resumiu-se a usar a framework `android.os.Build` no ficheiro `MainActivity.kt` de modo a obter as informações solicitadas no enunciado sobre a build atual e armazená-las em variáveis constantes (uso de val em vez de var). Após obter todas essas informações, acedeu-se ao MultiLine Text Widget, presente no layout no ficheiro `activity_main.xml`, através do seu id e colocou-se nele uma string com todas estas variáveis presentes, através da função “setText”.

## 5. Testing and Validation
Para testar cada versão da aplicação, foi utilizado o emulador Android Virtual Device (AVD) configurado para o Pixel 9 Pro e API 34 (UpsideDownCake) e um dispositivo móvel Android físico. A estratégia de teste passou por simplesmente visualizar nestes dispositivos se a componente Multi Line Widget aparecia e mostrava todas as informações solicitadas no enunciado. O test case utilizado passou simplesmente por correr a aplicação no dispositivo e verificar se todas as informações apareciam no ecrã.

## 6. Usage Instructions
1. Abrir o Android Studio (versão Panda 1 | 2025.3.1 ou superior) e selecionar `Open` apontando para a diretoria do projeto.
2. No Gestor de Dispositivos (Device Manager), iniciar um AVD (ex: Pixel 9 Pro) ou ligar um dispositivo android compatível por usb.
3. Clicar no botão "Play" (verde) na barra de ferramentas ou utilizar `Shift + F10` para compilar e instalar o APK no emulador.
4. Ver as informações que aparecem na interface.

---

# Development Process

## 12. Version Control and Commit History
O desenvolvimento da aplicação foi seguido e guardado através de um repositório Git local. No início foi feito um commit inicial e à medida que era cumprida uma funcionalidade, era feito um commit. Infelizmente, como inicialmente pensei que apenas seria realizado um repositório para todos os exercícios do enunciado e depois tive de separar os exercícios em diferentes repositórios, perderam-se alguns commits e existem alguns commits baralhados.

## 13. Difficulties and Lessons Learned
As dificuldades que tive no desenvolvimento da aplicação foram essencialmente encontrar onde estava disponível cada informação na framework “android.os.Build”, sendo que haviam informações que se encontravam mais “escondidas” e perceber como colocar a informação formatada como queria no MultiLine Text Widget. Aprendi que, devia ter pesquisado sobre a framework primeiro antes de tentar trabalhar com a mesma.

## 14. Future Improvements
Poderia ser adicionado um layout para paisagem (landscape) de modo a tornar a aplicação mais interativa.

## 15. AI Usage Disclosure (Mandatory)
Tal como foi proposto no enunciado, nenhum destes exercícios foi desenvolvido usando inteligência artificial. Devido a ter começado a aprender sobre como usar o Android Studio e Kotlin, decidi também não utilizar autocomplete de modo a conseguir ter uma aprendizagem mais ativa.
