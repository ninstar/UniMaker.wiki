<img alt="Card" src="https://i.imgur.com/UDyoxXf.png" width="100%">

**UniMaker • Manual** // Versão: ``1.2`` [UniMaker 1.S]

1. [Guia do Usuário](#guia-do-usuário)  
1.1 [Básico](#básico)  
1.2 [Solução de Problemas](#solução-de-problemas)  
1.3 [Perguntas e Respostas](#perguntas-e-respostas)  
2. [Guia de Customização](#guia-de-customização)  
2.1 [Primeiros Passos](#guia-de-customização)  
2.2 [Referência](#referência)  
2.3 [Usando Temas](#usando-temas)  
3. [Guia do Desenvolvedor](#guia-do-desenvolvedor)  
3.1 [Compilando](#compilando)  
3.2 [Importando Músicas](#importando-músicas)  

# Guia do Usuário

*Esta seção foi feita para ser consultada por qualquer usuário.*

## Básico

### Controles do jogador

|Ação		|Tecla (Teclado)		|Botão (Gamepad)
|-|-|-
|**Mover**	|◁, ▷ *ou* A, D		|◁, ▷
|**Agachar**|▽ *ou* S				|▽
|**Saltar**	|X, P *ou* Shift		|B *ou* X
|**Correr**	|Z, O *ou* Ctrl			|A *ou* Y
|**Girar**	|△ *ou* W + **Jump**	|L *ou* R

### Teclas de atalho

|Tecla			|Ação
|-|-
|**SPACEBAR**	|Teste rápido seu nível.
|**ALT**		|Teste seu nível desde o início.
|**TAB**		|Abre o menu de elementos.
|**L**			|Alterna visibilidade do layout.
|**G**			|Alterna visibilidade / tipo de grade.
|**V**			|Alterna visibilidade do jogador.
|**T**			|Alterna rastros do jogador.
|**ESCAPE**		|Abre o menu principal.
|**END**		|Enquanto estiver jogando um nível: Começar do início.

### Gerenciando níveis

Ao clicar no ícone do **coursebot** <img alt="coursebot" src="https://i.imgur.com/HK6vvU7.png" width="24">, as seguintes opções estarão disponíveis:

- <img alt="save" src="https://i.imgur.com/YJoLbH3.png" width="16"> **Salvar** - Exporta seu nível em um arquivo para seu armazenamento local.
- <img alt="load" src="https://i.imgur.com/mFt2Htn.png" width="16"> **Carregar** - Importa um arquivo de nível de seu armazenamento local. Ele substitui todos os dados atualmente carregados no criador de níveis, certifique-se de salvar seu nível atual antes de carregar outro.
- <img alt="image" src="https://i.imgur.com/xov59pV.png" width="16"> **Imagem** - Gera uma imagem ``.png`` do nível atual. Você pode usá-lo como uma prévia ao compartilhar seu nível.

### 🌐 Carregando níveis da internet

Ao carregar níveis, você pode facilmente importá-los diretamente da internet:

1. Selecione a opção para abrir um nível como faria normalmente.
2. Procure pelo nível que deseja jogar (deve estar em ``.uni`` ou ``.unis``) e copie seu URL.
3. Cole-o na barra de **nome**, selecione **abrir** e espere até que o nível seja baixado e iniciado automaticamente.

> **Obs.:** Isto não funcionará com níveis compactados em ``.zip``.

### Apagando / colocando elementos no nível

- <img alt="place" src="https://i.imgur.com/Fagzu3F.png" width="16"> **Colocar**
	1. Selecione um elemento no menu **Elementos**.
	2. Em seu nível, **clique com o botão esquerdo** para colocar o elemento selecionado em uma área vazia.
- <img alt="erase" src="https://i.imgur.com/nWj0ZJU.png" width="16"> **Apagar**
	1. Posicione o mouse sobre algum elemento do nível.
	2. **Clique com botão direito** para remover esse elemento.

![Reproduction](https://i.imgur.com/7zcJYXb.gif)

> **Dica:** Você pode colocar ou apagar vários elementos segurando um dos botões. Você também pode limpar sua seleção atual ao clicar no ícone da **borracha** <img alt="eraser" src="https://i.imgur.com/7NZwbYi.png" width="24">.

### Colocando itens dentro de blocos

1. Coloque um item e um bloco em uma área vazia separados uns dos outros.
2. Arraste o item sobre o bloco pressionando e segurando o **botão esquerdo do mouse**.
3. Solte o item soltando o **botão esquerdo do mouse**.

![Reproduction](https://i.imgur.com/wZNTSQr.gif)

### Acessando versões alternativas de um elemento

1.	Selecione um elemento no menu **Elementos**.
2. Pressione *SHIFT* ou *E*.

![Reproduction](https://i.imgur.com/jTCR3su.gif)

> **Obs.:** Nem todos os elementos têm uma versão alternativa.

### Alterando o tamanho das plataformas semi-sólidas

1. Coloque o elemento semi-sólido em uma área vazia.
2. Segure esse semi-sólido ao pressionar e segurar o **botão esquerdo do mouse**.
3. Pressione e segure o **botão direito do mouse** também.
4. Com os dois botões pressionados:
	- Pressione **seta para a esquerda ou direita** para diminuir e aumentar o **tamanho horizontal**.
	- Pressione **seta para cima ou para baixo** para diminuir e aumentar o **tamanho vertical**.
5. Após alterar o tamanho, primeiro solte o **botão direito do mouse** e depois o **botão esquerdo** para colocar o elemento na área novamente.

![Reproduction](https://i.imgur.com/xH2QyCM.gif)

> **Dica:** Você também pode usar as teclas WASD.

##  Solução de Problemas

### **Soluções gerais** 

Os seguintes passos podem evitar/resolver problemas comuns relacionados ao funcionamento geral do jogo:

+ Vá até o arquivo ``.zip`` que você baixou contendo o jogo, clique com botão direito do mouse sobre o arquivo e vá em ``Propriedades``, marque a caixa ``Desbloquear`` e clique no botão **aplicar**, extraia o jogo novamente e então o execute como **administrador** se possível. Isso pode resolver problemas relacionadas a permissões.

+ Evite armazenar o jogo e seus arquivos em diretórios com caracteres especiais (Ex.: ``â,Ñ,ç,&.``). Se você ainda estiver tendo algum problema com a inicialização do jogo, tente move-lo para o drive principal, geralmente ``C\``.

### Soluções específicas

• **Não consigo salvar meu nível, o arquivo não aparece.**
> Por razões desconhecidas, não é possível salvar os níveis no mesmo diretório do jogo, você pode tentar salvar em um diretório diferente. É sempre recomendável executar o jogo como administrador.

• **Não consigo carregar meu nível, ele está incompleto / totalmente vazio.**
> O arquivo não foi gerado corretamente, algo pode ter interrompido o processo de exportação, geralmente quando o jogo é fechado durante o processo de salvamento ou aparece algum fatal error. Não há como recuperá-lo.

• **As músicas não estão tocando.**
> Tente mover o diretório do jogo para um local mais curto. Se estiver em um driver diferente, tente movê-lo para o principal (geralmente ``C:\``).

• **Estou tendo problemas de desempenho.**
> Tente alterar as configurações gráficas no jogo: defina **vsync** para ``LIG. (Alt.)`` ou defina **process. gráfico** para ``Normal``. Se o problema for com um nível específico, verifique o tamanho dos arquivos de customização, essa pode ser a causa.

• **Não consigo alterar a ligação das teclas.**
> Não é possível nas versões betas, no entanto, você pode usar gamepads compatíveis com *DirectInput* ou *Xinput* ativando-o no menu de configurações.

• **Estou usando um gamepad, mas o mapeamento de botões não funciona como o esperado.**
> Nesse caso, eu recomendo usar um software terceiro para mapear os controles, você pode tentar algo como [antimicro](https://github.com/AntiMicro/antimicro).

## Perguntas e Respostas

• **Por que não posso usar warp pipes/canos?**
> A atual beta não oferece suporte para múltiplas sub-áreas, por enquanto os canos podem ser usados como decoração, assim como alguns outros recursos que ainda estão em fase beta.

• **Onde posso compartilhar meus níveis com outras pessoas?**
> No servidor oficial no [Discord](https://discord.me/marionetwork) ou em qualquer outro local de sua escolha. Você também pode compartilhar seus temas!

• **Como criar e usar temas customizados?**
> Role para baixo até a seção **Guia de Customização**.

• **Como faço para compartilhar meu nível se eu usar alguma customização?**
> Da mesma maneira que você faria normalmente, a única diferença é que você deve compartilhar os arquivos de customização juntamente ao arquivo do nível, você pode fazer isso facilmente colocando tudo em um único arquivo ``.zip``.

• **Por que algumas partes das customizações parecem não ser utilizadas?**
> As customizações são projetadas para serem compatíveis com novos recursos que estarão disponíveis em futuras versões.

• **Qual é a diferença entre a versão atual e anteriores?**
> Melhorias de desempenho, temas e efeitos melhorados, suporte para customizações e no geral uma experiência mais estável. A versão 1.2 é compatível com todos os níveis criados com versões anteriores. Este é o último open beta disponível no momento.

• **O jogo receberá novas atualizações?**
>  2D Universe Studio (ou apenas UniStudio) é a a futura versão que ainda está em desenvolvimento, É uma revisão de todo o projeto contendo vários novos recursos, como: novos inimigos e itens, gráficos e trilha sonora completamente renovados e um novo criador de níveis. 
>  **Dica:** Você pode encontrar o devlog no meu servidor no [Discord](https://invite.gg/ninstar).

• **A próxima versão já é jogável?**
> Ainda não há nenhuma beta aberto ainda, a beta aberta mais recente é a versão 1.2. 
> **Obs.:** 2D Universe Studio não tem data de lançamento definida. Se você é um desenvolvedor, pode encontrar o código fonte do projeto em [ninstar/UniStudio](https://github.com/ninstar/UniStudio/).

• **Existe uma versão mobile?** (Android, iOS)
> Não oficialmente, e não tenho planos de fazer uma devido a limitações técnicas, o UniMaker têm funções essenciais limitadas aos desktops.

• **⚠  Como apago meu registro de pontuação e níveis jogados?**
> Primeiro feche o UniMaker e abra o explorador de arquivos, na barra de endereço, digite: ``%localappdata%\UniMaker`` e em seguida, exclua ``settings.ini``.

# Guia de Customização

## Primeiros Passos

Primeiro, você deve procurar uma base, na pasta ``/Courses/[Customization Example]`` existem três modelos diferentes que você pode usar:

- **Simple** [Recomendado]
- **Layers, Parallax & Particles**
- **Animations**

Após escolher um modelo, modifique todos os recursos que desejar com um editor de imagens (para sprites) e um editor de áudio (para músicas) de sua escolha.

Aqui estão algumas recomendações que você deve levar em consideração:

1. O UniMaker usa **animações baseadas em faixas** (Strip), portanto, para todas as animações, cada quadro fica ao lado do outro em um único arquivo.
	- Se você estiver usando Aseprite para fazer seus sprites, você pode exportar suas animações no formato correto indo até ``File`` > ``Export Sprite Sheet`` e então alterando ``Sheet Type`` para ``Horizontal Strip``.
2. **Não exceda os limites do sprite**, exceto plano de fundo e camadas de efeitos.
3. **Você pode definir qualquer tamanho para o plano de fundo**, mas lembre-se de que isso pode afetar o desempenho para você e outras pessoas, o mesmo se aplica a sprites com muitos quadros de animação.
4. **Todos os sprites devem ter um canal alpha** para transparência, não é possível usar as cores chaves para serem removidas automaticamente (por exemplo: verde ou magenta).
5. **Todos os arquivos de música devem estar em** ``.ogg`` (*Vorbis*), este é o único
formato que o motor do UniMaker aceita.
	- Eu recomendo usar o [Audacity](https://www.audacityteam.org/) para exportar para este formato.

## Referência

Aqui está uma lista do conteúdo de cada arquivo de configuração e como usar seus parâmetros.

### ``uni_scenery.txt``

• **Base do arquivo**
```ini
[UNI_SCENERY]
underwater = 0
color_grid = 0

sprsheet_frames = 1
sprsheet_anim = 0
bg_frames = 1
bg_anim = 0

bg_color_r = 255
bg_color_g = 255
bg_color_b = 255

bg_camfixed = 0
bg_parallax_h = 1
bg_parallax_v = 0
bg_range_h = 0
bg_range_v = 0
bg_tiled_h = 1
bg_tiled_v = 1
bg_offset_h = 0
bg_offset_v = 0
bg_scroll_h = 0
bg_scroll_v = 0

emitter_type = 0
emitter_intensity = 0
```

• **Descrição dos parâmetros**

**underwater** = ...
|Estado|Resultado
|-|-|
|``0``|Sem água/lava.
|``1``|A área é preenchida por água.
|``2``|A área é parcialmente coberta por água.
|``3``|A área é parcialmente coberta por lava.

**color_grid** = ...
|Estado|Resultado
|-|-
|``0``|Preto, recomendado para fundos mais claros.
|``1``|Branco, recomendado para fundos mais escuros.

**sprsheet_frames** = ...  
**bg_frames** = ...
|Estado|Resultado
|-|-
|``Qualquer valor``| A quantidade de quadros para animar.

**sprsheet_anim** = ...  
**bg_anim** = ...
|Estado|Resultado
|-|-
|``Qualquer valor``| O intervalo de tempo em que a animação avança um quadro (em quadros).
> Como o jogo é executado a 60 quadros por segundo, se você o definir como ``60`` ele avançará 1 quadro a cada segundo, o mesmo se você o definir como ``120`` para avançar 1 quadro a cada 2 segundos ou ``30`` para avançar 2 quadros por segundo. Quanto menor, mais rápido.

**bg_color_r** = ...  
**bg_color_g** = ...  
**bg_color_b** = ...
|Estado|Resultado
|-|-
|``0`` ~ ``255``|Preenche o plano de fundo com uma específica cor componente. Veja a imagem abaixo:

![RGB Example](https://i.imgur.com/OjLyI06.png)

**bg_camfixed** = ...
|Estado|Resultado
|-|-|
|``0``|*Padrão*
|``1``|O plano de fundo é fixo em relação à posição da câmera.

**bg_range_h** = ...  
**bg_range_v** = ...
|Estado|Resultado
|-|-|
|``0``|*Padrão*
|``Qualquer valor``| A força de paralaxe do plano de fundo.
>É recomendado usar decimais. Exemplo: ``1.50`` (Lembre-se de usar ``.``, não use ``,`` para decimais!).

**bg_tiled_h** = ...  
**bg_tiled_v** = ...
|Estado|Resultado
|-|-|
|``0``|O plano de fundo não é desenhado em toda a área.
|``1``|*Padrão*

**bg_offset_h** = ...  
**bg_offset_v** = ...
|Estado|Resultado
|-|-|
|``Qualquer valor``|Posição inicial do plano de fundo (em pixels).
> Você também pode usar valores negativos.

**bg_scroll_h** = ...  
**bg_scroll_v** = ...
|Estado|Resultado
|-|-|
|``Qualquer valor``|Velocidade de rolagem do plano de fundo (em pixels).
> Valores negativos farão a rolagem ir na direção oposta. Você também pode usar decimais.

**emitter_type** = ...
|Estado|Resultado
|-|-|
|``0``|[*Padrão*] Nenhum.
|``1``|Emissor de **chuva**.
|``2``|Emissor de **neve**.
|``3``|Emissor de **tempestade de areia**.
|``4``|Emissor de **cinzas**.
|``5``|Emissor de **vento**.

**emitter_intensity** = ...
|Estado|Resultado
|-|-|
|``0``|*Padrão*
|``1``|Maior fluxo de partículas.

### ``uni_effect_X.txt``

``X`` representa o índice, pode variar de ``1`` a ``5``.

• **Base do arquivo**
```ini
[UNI_EFFECT]
opacity = 1.00
depth = 0
bmode = 0

frames = 1
anim = 0

camfixed = 0
parallax_h = 1
parallax_v = 0
range_h = 0
range_v = 0
tiled_h = 1
tiled_v = 1
offset_h = 0
offset_v = 0
scroll_h = 0
scroll_v = 0
```

• **Descrição dos parâmetros**

**opacity** = ...
|Estado|Resultado
|-|-|
|``0`` ~ ``1``|A opacidade da camada de efeito.
> É recomendado usar decimais. Exemplo: ``0.50`` = 50%

**depth** = ...
|Estado|Resultado
|-|-|
|``0``| A camada de efeito é colocada em segundo plano.
|``1``| A camada de efeito é colocada em primeiro plano.
> O índice do arquivo mencionado anteriormente também influencia na profundidade final da camada de efeito. Além disso, cada camada tem seu próprio intervalo de paralaxe. Veja a imagem abaixo:

![Depths](https://i.imgur.com/5g2sTFJ.png)

**bmode** = ...
|Estado|Resultado
|-|-|
|``0``|[*Default*] Modo de sobreposição **normal**.
|``1``|Modo de sobreposição **aditivo**.
|``2``|Modo de sobreposição **subtrativo**.
|``3``|Modo de sobreposição **máximo**.

Os próximos parâmetros compartilham as mesmas propriedades que os listadas à direita:

|Parâmetro	 			|Faz o mesmo que:
|-|-
|frames					|bg_frames
|anim					|bg_anim
|camfixed				|bg_camfixed
|parallax_h, parallax_v	|bg_parallax_h, bg_parallax_v
|range_h, range_v		|bg_range_h, bg_range_v
|tiled_h, tiled_v		|bg_tiled_h, bg_tiled_v
|offset_h, offset_v		|bg_offset_h, bg_offset_v
|scroll_h, scroll_v		|bg_scroll_h, bg_scroll_v

## Usando Temas

**[1]** Na interface do criador de níveis, vá para o **menu de temas** e selecione a opção "**?**";

![Step 1](https://i.imgur.com/PnySfuA.gif)
  
**[2]** Salve seu nível e crie uma pasta;

![Step 2](https://i.imgur.com/akdwTCE.gif)
  
**[3]** Mova o nível e todos os arquivos de customização para essa pasta;

![Step 3](https://i.imgur.com/pT6HeqJ.gif)
  
**[4]** Volte para o criador de níveis e carregue o mesmo arquivo de nível novamente.

![Step 4](https://i.imgur.com/wFShh0C.gif)
 
 
### Ativando camadas de efeito

Se você quiser usar efeitos customizados: clique no ícone **cat** para habilitá-los, mas só funcionará se houver pelo menos um arquivo ``uni_effect_X.png`` na pasta do nível.

![Step 5](https://i.imgur.com/6yzh2t8.gif)

> Você também pode usar camadas de efeito em qualquer tema interno.

### Ativando músicas customizadas em temas internos
 
Se você deseja usar músicas customizadas em outro tema: abra o **menu de áudio** e selecione a opção "**?**".

![Step 6](https://i.imgur.com/rpQq4GM.gif )

# Guia do Desenvolvedor

*Esta seção foi feita especificamente para desenvolvedores e pessoas interessadas em modificar o jogo.*

## Compilando

Para compilar você precisará de:

 - *GameMaker: Studio - v1.4.9999*
	1. Baixe o repositório.
	2. Selecione o arquivo ``.zip`` contendo a versão que você deseja compilar.
	3. Extraia o arquivo ``.zip``.
	4. Abra o arquivo ``.project.gmx`` extraído como um projeto.
	5. Vá para **File**> **Create Executable**.

> **Note:** Since these projects were written with GameMaker: Studio 1.4 when importing to GameMaker Studio 2 you will probably have to manually make some adjustments in order to compile it properly, such as converting some strings to real values and vice versa.
 
> **Obs.:** Como esses projetos foram escritos com o GameMaker: Studio 1.4 ao importar para o GameMaker Studio 2, você provavelmente precisará fazer alguns ajustes manualmente para compilá-lo corretamente, como converter algumas strings em valores reais e vice-versa.

## Importando Músicas

Por motivos de direitos autorais, nenhum dos códigos-fonte contém músicas em seus pacotes, mas você pode extraí-los de versões compiladas, siga estas etapas:

1. Baixe o executável compilado.
2. Vá para a subpasta ``UniMaker`` (onde o executável está localizado) e copie todos os arquivos ``.ogg``.
3. Abra seu projeto no GameMaker Studio, vá para a pasta ``Included Files`` visível na árvore de recursos e importe todos os arquivos que foram copiados.
4. Compile o projeto e pronto!