# Christmas Nightmare — A Última Estrela

Jogo 2D para navegador, baseado na história de Lia, da Vila de Véspera e da Fundição dos Sinos. Inclui quatro capítulos, inimigos, enigmas, cenas narrativas e finais diferentes.

## 🎨 Novidades: Personagens com Renderização SVG Realista

A versão atual inclui sistemas de renderização aprimorados para todos os personagens do jogo:

### Personagens Renderizados em SVG
- **Lia (Protagonista)**: Renderização detalhada com cabelo texturizado, capa vermelha com padrões, rosto expressivo e botas
- **Zelador**: Corpo alongado com corcunda realista, faixas orgânicas nos olhos, dentes tortos, chapéu amassado e braços desproporcionais
- **Cozinheiro**: Silhueta robusta com avental manchado de sangue, cutelo realista com brilho de luz, chapéu de chef e rosto caído
- **Boneca de Porcelana**: Vestido vitoriano fluido, pescoço articulado, rachaduras no rosto, olhos frios e cabelo em cachos com fita
- **Presenteiro (Boss Final)**: Uniforme natalino com fivela dourada, chapéu de Papai Noel com pompom, rifle metálico e sorriso maléfico com cicatriz

### Sistema de Renderização
O código inclui:
1. **Funções SVG Canvas-agnostic**: `drawLiaSVG()`, `drawZeladorSVG()`, `drawCozinheinoSVG()`, `drawBonecaSVG()`, `drawPresenterioSVG()`
2. **CharacterRenderer**: Sistema de cache e renderização otimizado que converte SVG em canvas
3. **drawLiaRealista()**: Função especializada para renderizar Lia com iluminação 3D, gradientes realistas e animações

Estes personagens são muito mais detalhados e realistas do que a versão anterior, com:
- **Gradientes complexos** para profundidade visual
- **Iluminação 3D** com sombras e reflexos
- **Padrões e texturas** para realismo
- **Proporções realistas** baseadas em design artístico

## Jogar

Abra `index.html` em um navegador atualizado. No celular, abra o arquivo no navegador e vire o aparelho na horizontal. Nenhuma instalação ou conexão é necessária depois de obter o arquivo. Esta versão é um jogo para navegador, não um aplicativo APK.

Toque em **Novo jogo** e toque na tela para avançar o prólogo e cada fala das cenas. No computador, use espaço ou Enter para avançar; P pula a cena de transição inteira. No jogo, mantenha pressionados os botões de movimento, correr e isqueiro enquanto precisar. **Agachar** permite caminhar abaixada, mas não deixa Lia invisível para os monstros. Para se proteger, fique no chão dentro de um esconderijo e segure **Esconder**; solte para sair. Enquanto está escondida, Lia fica parada e guarda o isqueiro.

Use **Examinar** perto de objetos; nos enigmas, use as setas para selecionar e ajustar, **Confirmar** para tentar e **Fechar** para sair. **Distrair** arremessa um enfeite, e **Diário** reúne as memórias descobertas.

Na cozinha, o forno é opcional e guarda uma relíquia. No campanário, ajuste o relógio para abrir o caminho para o final. O jogo pausa quando a aba fica oculta ou o celular é virado para a vertical.

Cada capítulo tem uma lanterna de ponto de descanso: ao passar por ela no chão, Lia ativa um checkpoint. Depois de uma captura, a tela de morte mostra a animação de cada monstro e duas opções: **Continuar**, que volta ao último checkpoint do capítulo (as caixas voltam às posições iniciais e o progresso dos enigmas permanece), e **Menu principal**. Enter ou espaço escolhem Continuar; Esc vai ao menu. A tela também mostra as mortes no capítulo, o tempo da tentativa, o melhor tempo já registrado e as memórias coletadas.

Ao terminar um capítulo, o tempo de jogo é gravado como recorde daquele capítulo, sem contar as cenas nem os painéis de dica. O recorde fica salvo no navegador. No primeiro capítulo, uma faixa com os controles aparece no início da fase e some sozinha depois de cerca de 10 segundos de jogo.

O Zelador reage a passos rápidos e à luz. O Cozinheiro avisa antes de investir: saia da trajetória. Aponte o isqueiro para a Boneca de perto para paralisá-la temporariamente. O Presenteiro mira antes de disparar; esconda-se, saia da linha ou use obstáculos como cobertura. Enfeites podem distrair os quatro.

No computador, use A/D ou as setas para mover, Shift para correr, C para esconder, S ou seta para baixo para agachar, espaço para pular, E para examinar, F para o isqueiro, G para distrair e Tab para abrir o diário. C funciona apenas em esconderijos; Shift+S durante uma corrida inicia um deslize. M liga ou desliga o som. Cada monstro tem um som próprio na captura, e o retorno ao checkpoint também tem um tom. Use Esc para pausar; na pausa, Esc continua e Q volta ao menu. No celular, use os botões **Pausa**, **Continuar** e **Menu**.

O progresso é salvo no navegador do dispositivo. **Novo jogo** apaga o progresso desta versão; **Continuar** retoma o último ponto salvo. Ao voltar ao menu, a posição desde o último checkpoint é perdida. Limpar os dados do navegador também pode apagar o progresso. **Novo jogo** também apaga o tutorial, mas os recordes de tempo e o número de vitórias são mantidos. Se o navegador bloquear o armazenamento, um aviso aparecerá na tela.

Ao vencer o jogo, a tela final mostra o número de vitórias e a melhor soma dos tempos dos quatro capítulos. Isso libera **Nova Partida+** no menu: o jogo recomeça do zero, com os inimigos cerca de 30% mais rápidos, e a tag aparece no canto superior direito.

No menu, a opção **Dificuldade** alterna entre Fácil, Normal e Difícil. Ela muda a velocidade dos inimigos (80%, 100% e 125%) e fica salva no navegador, inclusive ao usar **Novo jogo**. Se não estiver em Normal, a dificuldade aparece no canto superior direito junto com a Nova Partida+.
