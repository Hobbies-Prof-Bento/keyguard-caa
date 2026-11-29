# Keyguard para comunicação alternativa (CAA)

Uma placa rígida com um furo em cima de cada botão do aplicativo de comunicação, para quem tem dificuldade de acertar o toque na tela do tablet.

![O tablet, a placa e os dois juntos](docs/guia/img/01_conceito.png)

> **Estado: protótipo modelado, ainda não fabricado nem testado com usuários.** As medidas dos exemplos são de referência e precisam ser conferidas no tablet de verdade antes de cortar ou imprimir qualquer peça.

## Para quem é

Muitas pessoas que não falam, ou falam pouco, se comunicam tocando em figuras num aplicativo de tablet (Matraquinha, Livox, ABC Autismo e outros). Cada figura é um botão: a pessoa toca em "água" e o tablet fala "água".

Para quem tem tremor, movimentos involuntários ou pouco controle da mão, acertar o botão certo é difícil. O dedo escorrega, toca o vizinho, arrasta, ou a mão cansa por não ter onde apoiar. O **keyguard** (às vezes chamado de "colmeia", como a peça que faz o mesmo em teclados de computador) é a placa que fica por cima da tela e resolve isso.

## Como funciona

A placa faz três coisas ao mesmo tempo:

1. **Guia o dedo.** O furo mostra onde está o botão e conduz o dedo até ele.
2. **Separa os botões.** A barra entre um furo e outro impede de tocar o botão do lado por engano.
3. **Dá apoio.** A pessoa pode descansar a mão ou deslizar o dedo sobre a placa sem acionar nada; o toque só acontece quando o dedo desce dentro de um furo.

![Corte mostrando o dedo dentro do furo e o dedo apoiado](docs/guia/img/02_corte_dedo.png)

A tela só reconhece pele, então o plástico da placa não aciona nada. Por isso a espessura importa: com menos de 3 mm o dedo apoiado pode encostar na tela sem querer; com mais de 5 mm o dedo, principalmente de criança, pode não alcançar a tela dentro do furo. A borda de cada furo tem um **chanfro**, como a boca de um funil, que deixa o dedo entrar fácil e não machuca a pele.

**O que o keyguard não faz:** não é terapia e não ensina a falar; é uma ajuda de acesso, como uma rampa para a cadeira de rodas. Cada placa serve para **um modelo de tablet e um layout do app**: se o app mudar a quantidade ou a posição dos botões, a placa precisa ser refeita. E não substitui a avaliação de um fonoaudiólogo ou terapeuta ocupacional, que é quem indica se o keyguard ajuda aquela pessoa.

## Quatro jeitos de prender a placa

O maior desafio prático é prender a placa sem que ela se mova e sem impedir de carregar o tablet.

| | A. Fita | B. Sanduíche | C. Encaixe impresso | D. Híbrido (recomendado) |
|---|---|---|---|---|
| Como é feita | 1 placa de acrílico cortada a laser | 5 a 6 placas de acrílico + parafusos | 1 peça impressa em 3D | 1 placa de acrílico + 6 presilhas impressas |
| Como prende | velcro ou fita de engate na moldura preta do tablet | o tablet fica fechado entre as placas | a peça abraça a borda do tablet e "clica" | presilhas em C apertam placa e tablet pela borda |
| Tira e põe fácil? | sim | não (precisa de chave) | sim | sim |
| Funciona com capinha? | sim, se a frente ficar livre | não | sim, se for feita com a medida da capinha | só se a borda ficar livre |
| Ponto fraco | a fita levanta a placa e pode descolar | pesado e com muitas peças | precisa de impressora grande | presilha é peça pequena |

| Sanduíche | Encaixe impresso | Híbrido |
|---|---|---|
| ![Vista explodida do sanduíche](docs/guia/img/06_sanduiche_explodido.png) | ![Peça impressa vista de cima](docs/guia/img/07_encaixe3d_vista.png) | ![Placa com as presilhas](docs/guia/img/12_hibrido_vista.png) |

A comparação completa entre acrílico, impressão 3D e a solução híbrida está em [docs/ANALISE_ACRILICO_X_3D.md](docs/ANALISE_ACRILICO_X_3D.md).

## Como fazer uma placa

![As sete etapas](docs/guia/img/00_fluxo.png)

1. **Medir o tablet** com régua de aço ou paquímetro, deitado na posição de uso, usando a [ficha de medição](docs/guia/FICHA_MEDICAO.md). A fábrica não publica onde a imagem começa dentro do vidro, e 2 mm de erro tiram o furo de cima do botão.
2. **Tirar uma captura de tela** do app na tela que a pessoa usa. Ela é a "planta" exata dos botões.
3. **Marcar os botões** sobre a captura (linhas, colunas e aberturas extras).
4. **Gerar os arquivos:** SVG e DXF para o laser, STL para a impressora e um resumo com as medidas.
5. **Cortar ou imprimir:** acrílico fundido (cast) de 3 mm no laser, ou PETG na impressora 3D. Corte antes um quadrado de teste para conferir medida e potência.
6. **Acabamento e conferência (obrigatório):** lixar e chanfrar todas as bordas e conferir no tablet se cada furo está em cima do seu botão, se a câmera e o carregador ficam livres e se a placa fica firme.
7. **Testar com a pessoa** seguindo o [roteiro de teste](docs/guia/ROTEIRO_TESTE.md): o importante é observar o uso de verdade, não só perguntar se gostou.

A ferramenta que marca os botões (passo 3) e o gerador paramétrico (passo 4) ainda não estão publicados neste repositório. Os arquivos de exemplo em `saida/` já foram gerados por eles para o Samsung Galaxy Tab A9+.

O guia completo, com todas as imagens, está em [docs/guia/GUIA.md](docs/guia/GUIA.md). Há também a versão [GUIA_completo.html](docs/guia/GUIA_completo.html), que abre direto no navegador e inclui a ficha de medição e o roteiro de teste.

## Uso no dia a dia

- **Colocar:** alinhe pelos cantos e pela câmera; nas versões A e C, pressione a borda até firmar.
- **Tirar:** levante por um canto, sem forçar o centro da placa.
- **Limpar:** pano macio com água e sabão neutro. Não use álcool em acrílico, porque ele causa rachaduras finas com o tempo.
- **Quando o app mudar:** confira se os furos ainda batem com os botões.
- **Pare e reavalie com o profissional** se a pessoa ficar mais lenta do que sem a placa, se irritar, não alcançar a tela, se a placa escorregar ou se aparecer vermelhidão na pele.

## Segurança

É uma peça para mãos, muitas vezes de criança. As bordas cortadas a laser são afiadas até serem lixadas, por isso o acabamento é obrigatório. Peças pequenas (parafusos do sanduíche, presilhas do híbrido) não devem ficar ao alcance de crianças que levam objetos à boca. Fotos ou dados de quem testar só com autorização, e sem rosto nem nome.

## O que tem aqui

| Pasta / arquivo | O que é |
|---|---|
| `docs/guia/GUIA.md` e `GUIA_completo.html` | Guia para quem nunca viu um keyguard, com imagens |
| `docs/guia/FICHA_MEDICAO.md` | Ficha para medir o tablet e os botões do aplicativo |
| `docs/guia/ROTEIRO_TESTE.md` | Roteiro para testar a placa com quem vai usar |
| `docs/ANALISE_ACRILICO_X_3D.md` | Acrílico, impressão 3D ou híbrido: comparação e recomendação |
| `configs/` | Configurações de exemplo para o Galaxy Tab A9+ (fita, sanduíche e encaixe impresso) |
| `saida/` | Arquivos prontos gerados a partir dos exemplos: SVG e DXF para o laser, STL para a impressora e um resumo com as medidas |

## Licença

Guia, configurações e arquivos de exemplo: Creative Commons Atribuição 4.0 Internacional (CC BY 4.0), ver `LICENSE`. Pode usar, adaptar e distribuir, desde que cite: "Keyguard CAA, de Clístenes Grizafis Bento (MetaBee)".

## Autor

Clístenes Grizafis Bento · [MetaBee](https://metabee.tec.br)
