# Keyguard para comunicação alternativa — guia para quem nunca viu um

> Versão 0.1 — 28/11/2026. Protótipo **ainda não testado com usuários**. As medidas dos
> arquivos de exemplo são de referência e **precisam ser conferidas no tablet de verdade**
> antes de cortar qualquer peça.

---

## 1. O que é

Muitas pessoas que não falam, ou falam pouco, se comunicam tocando em figuras num aplicativo
de tablet (Matraquinha, Livox, ABC Autismo e outros). Cada figura é um botão: a pessoa toca
em "água", e o tablet fala "água".

Para quem tem tremor, movimentos involuntários ou pouco controle da mão, acertar o botão certo
é difícil. O dedo escorrega, toca o vizinho, arrasta, ou a mão cansa por não ter onde apoiar.

O **keyguard** (em português ainda não há nome consagrado; às vezes se diz "colmeia", que é o
nome usado para a mesma ideia em teclados de computador) é uma **placa rígida com um furo em
cima de cada botão** do aplicativo. Ela fica por cima da tela.

![O tablet, a placa e os dois juntos](img/01_conceito.png)

## 2. Como funciona

A placa faz três coisas ao mesmo tempo:

1. **Guia o dedo.** O furo mostra onde está o botão e conduz o dedo até ele.
2. **Separa os botões.** A barra entre um furo e outro impede de tocar o botão do lado por engano.
3. **Dá apoio.** A pessoa pode descansar a mão ou deslizar o dedo sobre a placa sem acionar
   nada; o toque só acontece quando o dedo desce dentro de um furo.

![Corte mostrando o dedo dentro do furo e o dedo apoiado](img/02_corte_dedo.png)

A tela do tablet só reconhece pele (ou caneta própria). O plástico da placa **não** aciona
nada. Por isso a espessura importa:

- placa **fina demais** (menos de 3 mm): o dedo apoiado pode encostar na tela sem querer;
- placa **grossa demais** (mais de 5 mm): o dedo, principalmente de criança, pode não alcançar
  a tela dentro do furo.

O ponto certo depende do tamanho do dedo e do tamanho do furo. **Isso é uma das coisas que o
teste precisa descobrir.**

A borda de cada furo tem um **chanfro** (uma borda inclinada, como a boca de um funil). Ele
deixa o dedo entrar fácil e evita que a borda reta "morda" a pele.

### O que o keyguard **não** faz

- Não é terapia e não ensina a falar. É uma ajuda de acesso, como uma rampa é para uma
  cadeira de rodas.
- Não serve para qualquer tablet nem para qualquer app: cada placa é feita para **um modelo
  de tablet + um layout do app** (quantidade e posição dos botões). Se o layout do app mudar
  (mais botões, tela diferente), a placa precisa ser refeita.
- Não substitui a avaliação de um fonoaudiólogo ou terapeuta ocupacional, que é quem
  indica se o keyguard ajuda aquela pessoa.

## 3. Os três jeitos de prender a placa

O maior desafio prático é **prender a placa sem que ela se mova**, e sem impedir de carregar
o tablet. Este projeto prepara quatro opções. A **D (híbrida)** é a recomendada para começar;
a comparação completa está em [ANALISE_ACRILICO_X_3D.md](../ANALISE_ACRILICO_X_3D.md).

| | A. Fita | B. Sanduíche | C. Encaixe impresso | D. Híbrido |
|---|---|---|---|---|
| Como é feita | 1 placa de acrílico cortada a laser | 5 a 6 placas de acrílico cortadas a laser + parafusos | 1 peça impressa em 3D | 1 placa de acrílico + 6 presilhas impressas |
| Como prende | tiras de velcro ou fita de engate coladas na moldura preta do tablet | o tablet fica fechado entre as placas, apertadas por parafusos | a peça abraça a borda do tablet e "clica" | presilhas em C apertam placa e tablet pela borda |
| Tira e põe fácil? | sim | não (precisa de chave) | sim | sim |
| Funciona com capinha? | sim, se a capinha deixar a frente livre | não, só tablet sem capinha | sim, se for feita com a medida da capinha | só se a capinha deixar a borda livre |
| Chanfro nos furos | só com segunda camada ou lixando | lixando | sim, já sai pronto | lixando |
| Ponto fraco | a fita levanta a placa alguns mm e pode descolar | pesado (quase 1 kg com o tablet) e muitas peças | precisa de impressora grande | presilha segura só por aperto; é peça pequena |

### A. Placa presa com fita

Uma única placa do tamanho exato do tablet, com os furos. Tiras finas de velcro ou de fita
de engate (tipo "Dual Lock") são coladas na **moldura preta** do tablet (fora da área da tela)
e na parte de baixo da placa. As marcas gravadas na placa mostram onde colar.

![Onde colar as tiras](img/10_fita_posicoes.png)

Opcional: uma segunda placa, com furos um pouco maiores, colada por cima da primeira. O degrau
entre as duas funciona como um chanfro simples.

![Desenho de corte da opção com fita](img/04_pecas_fita.png)

> Atenção: a fita tem espessura. Ela levanta a placa da tela e o dedo precisa descer mais.
> Use a fita mais fina que segurar bem e meça o resultado.

### B. Sanduíche de acrílico (sem cola)

Uma **tampa** com os furos, **molduras** que têm a espessura do tablet (o tablet fica dentro
delas), e um **fundo**. Parafusos M3 atravessam tudo pela borda. As molduras têm aberturas
para a entrada do carregador e para os botões laterais.

![Vista explodida do sanduíche](img/06_sanduiche_explodido.png)

![As peças a cortar](img/05_pecas_sanduiche.png)

É a opção mais firme: a placa não sai do lugar de jeito nenhum. Em compensação, o tablet só
sai abrindo os parafusos.

### C. Encaixe impresso em 3D

Uma peça única com uma **saia** que desce pela lateral do tablet e pequenos **dentes (travas)**
que passam por baixo da borda e seguram o aparelho. Os furos já saem com chanfro.

![Peça impressa vista de cima](img/07_encaixe3d_vista.png)

![Detalhe do canto](img/08_encaixe3d_detalhe.png)

![Corte da borda: saia e trava](img/09_encaixe3d_corte.png)

### D. Híbrido: placa de acrílico + presilhas impressas (recomendado)

Uma única placa de acrílico cortada a laser, do tamanho do tablet, com pequenos rasgos na borda.
Seis **presilhas** impressas em 3D, em forma de "C", apertam placa e tablet juntos pela borda.
Um dente de cada presilha entra num rasgo da placa, e assim a placa não escorrega. Tira e põe
sem ferramenta, e a presilha é tão pequena que cabe em qualquer impressora.

![Placa com as presilhas](img/12_hibrido_vista.png)

![Corte da presilha](img/13_presilha_corte.png)

![Presilha impressa](img/14_presilha_3d.png)

Junto vêm 4 presilhas de teste com apertos diferentes: imprima, experimente e fique com a que
segura firme sem precisar forçar.

> Atenção: a presilha é peça pequena. Para crianças que levam objetos à boca, prefira a opção C
> ou cole as presilhas.

> Limite prático: a peça do exemplo tem 262 x 174 mm. Ela **não cabe** nas impressoras 3D
> mais comuns (mesa de 220 x 220 mm ou 256 x 256 mm). Precisa de uma mesa de pelo menos cerca
> de 265 x 180 mm. Se não houver, a alternativa futura é dividir a peça em duas metades.

## 4. Passo a passo para fazer uma placa

![As sete etapas](img/00_fluxo.png)

### Passo 1 — Medir o tablet

Use régua de aço ou paquímetro e preencha a **[ficha de medição](FICHA_MEDICAO.md)**.
Todas as medidas são com o tablet **deitado** (paisagem), na posição em que a pessoa usa.

![O que medir](img/03_medicao.png)

Por que medir se a fábrica publica as medidas? Porque a fábrica publica o tamanho do tablet,
mas **não** publica exatamente onde a imagem começa dentro do vidro, o raio dos cantos ou a
posição da câmera. Um erro de 2 mm ali e o furo fica fora do botão.

### Passo 2 — Tirar uma captura de tela do app

No tablet, abra o app de comunicação **na tela que a pessoa usa**, com o tablet deitado, e
tire uma captura de tela (na maioria dos Android: botão liga + volume para baixo ao mesmo
tempo). Envie a imagem para o computador.

A captura é a "planta" exata dos botões: ela tem o mesmo número de pontos (pixels) que a tela.

### Passo 3 — Marcar os botões

Abra o arquivo `ferramentas/marcador-de-botoes.html` no navegador do computador (dois cliques). *(Esta ferramenta ainda não está publicada neste repositório.)*
Carregue a captura, informe quantas linhas e colunas de botões o app tem, e arraste o mouse do
canto do primeiro botão até o canto do último. A ferramenta mostra os furos em vermelho por cima
da imagem. Se faltar algo (como a barra onde aparece a frase), marque como "abertura extra".

![Ferramenta marcando os botões](img/11_marcador.png)

No fim, copie o resultado. Ele vai para o arquivo de configuração no passo 4.

### Passo 4 — Gerar os arquivos

Esta etapa é feita por quem cuida da parte técnica. No computador com Python:

```
pip install shapely ezdxf manifold3d numpy
cd gerador
python keyguard.py ../configs/exemplo-tab-a9plus-fita.json
```

Antes, copie um dos arquivos de exemplo em `configs/`, troque as medidas pelas da ficha e o
campo `layout` pelo que saiu do marcador. Os arquivos prontos aparecem em `saida/`:

- `.svg` e `.dxf`: para a máquina de corte a laser (linha vermelha = cortar, azul = gravar);
- `.stl`: para a impressora 3D;
- `RESUMO.md`: tamanho de cada furo, tamanho das peças e avisos.

O gerador ainda não está publicado neste repositório; os arquivos de `saida/` são exemplos já gerados por ele.

### Passo 5 — Cortar ou imprimir

**Corte a laser:** acrílico de 3 mm (de preferência acrílico **cast/fundido**, que corta com
borda mais limpa). Antes da peça inteira, corte um quadrado pequeno de teste com um furo para
conferir a medida e a potência da máquina. Leve o arquivo em escala 1:1 (milímetros).

**Impressão 3D:** PETG é a escolha indicada (mais resistente e um pouco flexível, bom para as
travas). Imprima com a face de cima da placa virada para a mesa.

### Passo 6 — Acabamento e conferência (obrigatório)

Esta é uma peça para mãos, muitas vezes de criança:

- passe lixa d'água (220 e depois 400) em **toda** borda externa e na borda de **cada** furo;
- num acrílico cortado, use uma broca escareadora ou lima para fazer o chanfro nos furos de cima;
- passe o dedo em todo lugar: não pode haver ponta, rebarba ou canto vivo;
- coloque a placa no tablet e confira: cada furo está em cima do seu botão? a câmera ficou livre?
  o carregador entra? a placa fica firme?

### Passo 7 — Testar com a pessoa

Siga o **[roteiro de teste](ROTEIRO_TESTE.md)**. O importante é **observar o uso de verdade**,
não só perguntar se gostou.

## 5. Uso no dia a dia

- **Colocar:** alinhe pelos cantos e pela câmera; nas versões A e C, pressione a borda até firmar.
- **Tirar:** levante por um canto, sem forçar o centro da placa.
- **Limpar:** pano macio com água e sabão neutro. **Não** use álcool em acrílico: ele causa
  rachaduras finas com o tempo.
- **Quando o app mudar** (atualização, nova prancha com mais botões): confira se os furos ainda
  batem. Se não, a placa precisa ser refeita para o novo layout.
- **Sinais de que algo não está bem:** a pessoa fica mais lenta do que sem a placa, se irrita, o
  dedo não alcança a tela, a placa escorrega, ou aparece vermelhidão na pele. Pare e reavalie
  com o profissional que acompanha.

## 6. Perguntas frequentes

**Serve no meu tablet?** Só se for feita para ele. O projeto tem exemplos com as medidas de
fábrica do Samsung Galaxy Tab A9+ e do Xiaomi Redmi Pad Pro, mas mesmo nesses modelos é preciso
medir antes de cortar.

**Serve em qualquer app?** Não. Serve para a tela do app que foi fotografada. Outro app, ou a
mesma tela com outra quantidade de botões, precisa de outra placa.

**Posso usar com capinha?** Nas opções A e C, sim, desde que as medidas sejam da capinha e
ela deixe a frente do tablet livre. Na opção B, não.

**O acrílico arranha a tela?** Pode, se houver sujeira ou areia entre os dois. Mantenha limpo.
Uma película na tela ajuda.

**É perigoso?** As bordas cortadas a laser são afiadas até serem lixadas. Por isso o passo 6 é
obrigatório. Peças pequenas (como parafusos da opção B) não devem ficar ao alcance de crianças
que levam objetos à boca.

## 7. Glossário

- **CAA:** comunicação aumentativa e alternativa; formas de se comunicar além da fala.
- **Keyguard:** a placa com furos sobre a tela.
- **Chanfro:** borda inclinada no furo, em vez de borda reta.
- **Layout:** a disposição dos botões na tela do app.
- **Captura de tela:** uma foto da tela tirada pelo próprio tablet.
- **SVG / DXF:** tipos de arquivo de desenho que a máquina de corte a laser lê.
- **STL:** tipo de arquivo de modelo 3D que a impressora lê.
- **Corte a laser:** máquina que corta chapas (como acrílico) seguindo um desenho.
- **PETG:** plástico usado em impressão 3D, resistente e pouco quebradiço.
