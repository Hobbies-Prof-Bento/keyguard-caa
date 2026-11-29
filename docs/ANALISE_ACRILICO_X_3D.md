# Acrílico, impressão 3D ou híbrido? — análise para o Redmi Pad Pro

29/11/2026. Base: as peças geradas pelo `gerador/keyguard.py` com as medidas de referência do
Redmi Pad Pro (280,0 x 181,85 x 7,52 mm, ficha oficial da Xiaomi). Massas e tamanhos abaixo foram
**calculados a partir dos arquivos gerados**, não estimados. Custos em reais **não** estão aqui
porque não foram cotados: a tabela diz o que pedir no orçamento.

## As quatro opções

| | Sanduíche de acrílico | Acrílico + fita | Peça 3D inteira | **Híbrido** (recomendado) |
|---|---|---|---|---|
| O que fabricar | 5 chapas de 3 mm (tampa, 3 molduras, fundo) | 1 chapa de 3 mm | 1 peça impressa | 1 chapa de 3 mm + 6 presilhas impressas |
| Tamanho da maior peça | 305 x 207 mm | 280 x 182 mm | 285 x 187 x 13 mm | 280 x 182 mm (presilha: 9 x 14 x 20 mm) |
| Material | 351 g de acrílico | 71 g de acrílico | ~125 g de PETG (peça maciça) | 71 g de acrílico + ~9 g de PETG |
| Peso junto com o tablet (571 g) | **~920 g** | ~640 g | ~700 g | ~650 g |
| Onde fazer no Brasil | qualquer loja de corte a laser / comunicação visual | idem | só impressora com mesa ≥ 300 mm, ou serviço | laser em qualquer loja + presilha em **qualquer** impressora |
| Fixação | firme, mas só abre com chave | fita/velcro, pode descolar e levanta a placa | trava na borda, tira e põe | presilhas por pressão, tira e põe |
| Chanfro nos furos | manual (escareador/lixa) | manual ou 2ª camada | **sai pronto** | manual (escareador/lixa) |
| Precisão dos furos | alta (laser) | alta | média; peça grande e plana pode empenar | alta (laser) |
| Resistência a queda | acrílico pode trincar | idem | **PETG não quebra fácil** | acrílico pode trincar; presilha é barata de repor |
| Peças pequenas soltas | parafusos M3 (risco de engolir) | não | não | presilhas de 20 mm (risco moderado; ver abaixo) |
| Trocar de app/layout | refazer a tampa | refazer a placa | reimprimir tudo | refazer só a placa; presilhas continuam |
| Trocar de tablet | refazer tudo | refazer a placa | reimprimir tudo | refazer placa e presilhas (pequenas) |

![Tamanho das peças x mesas de impressoras e laser](guia/img/15_tamanho_mesas.png)

## Por que não o sanduíche

Resolve a fixação, mas são 5 chapas, 351 g de acrílico e um conjunto de quase 1 kg na mão de
quem tem dificuldade motora. Para trocar o tablet de lugar ou carregar, precisa de chave. Fica
como plano B, caso nenhuma outra fixação segure.

## Por que não a peça 3D inteira (por enquanto)

É a melhor peça **no papel**: chanfro de verdade, PETG resistente, uma peça só. Os problemas são
práticos:

1. Com 285 x 187 mm ela **não cabe** em impressoras de 220 ou 256 mm, que são as mais comuns.
   Só em máquinas de 300 mm ou mais.
2. Uma placa grande, fina e plana é a peça mais propensa a **empenar** na impressão. Um
   empeno de 1 mm já faz a placa balançar sobre a tela. Isso **não foi testado**.
3. Dividir em duas metades encaixadas resolve o tamanho, mas cria uma emenda passando entre os
   botões, que é ponto fraco e lugar para prender sujeira.

Se você tiver acesso a uma impressora de 300 mm, vale imprimir uma também e comparar na bancada.

## Por que o híbrido

- A **placa** (a parte que precisa de precisão) sai do laser, que existe em qualquer cidade e
  corta essa peça numa chapa só, com furo exato.
- A **fixação** (a parte que precisa de forma 3D) vira 6 presilhas pequenas que cabem em qualquer
  impressora. Cada uma tem a forma de um "C" que aperta placa + tablet juntos pela borda, e um
  dente que entra num rasgo da placa, para ela não escorregar.
- Tira e põe sem ferramenta. Se uma presilha quebrar ou sumir, imprime outra.
- Se o app mudar, só a placa é refeita; as presilhas servem de novo.
- É a combinação que o briefing já apontava como caminho a testar ("acrílico cortado + peça impressa").

![Placa de acrílico com as presilhas](guia/img/12_hibrido_vista.png)

![Corte da presilha](guia/img/13_presilha_corte.png)

### Pontos fracos do híbrido (a bancada precisa responder)

- **A presilha segura só por aperto.** Por isso o gerador também faz 4 presilhas de teste
  (`teste_aperto_0.00mm` a `0.60mm`). Imprima as quatro, encaixe no tablet com a placa e escolha a
  que segura firme sem precisar de força. Depois ajuste `aperto` na configuração.
- **Chanfro manual.** Precisa passar escareador ou lixa em cada furo. Se ficar ruim, a opção
  `chanfro_escalonado` adiciona uma segunda chapa fina por cima, com furos maiores.
- **Acrílico trinca em queda.** Se for problema, a mesma placa pode ser cortada em PETG ou
  policarbonato (mais caros e mais difíceis de cortar a laser; perguntar ao fornecedor).
- **Presilha é peça pequena.** Com 9 x 14 x 20 mm, ela cabe no cilindro de 31,7 mm usado para
  definir "peça pequena" em brinquedos, ou seja, é risco para criança que leva objetos à boca. Para esse
  público, cole as presilhas com fita dupla face no verso ou use a versão 3D inteira.

## O que pedir no orçamento

- **Corte a laser:** "1 peça em acrílico cast 3 mm, transparente (ou fumê), 280 x 182 mm, arquivo
  DXF/SVG em mm, só corte". Perguntar também o preço em PETG e policarbonato 3 mm.
- **Impressão das presilhas:** 6 + 4 de teste, PETG, ~15 g no total. Qualquer impressora.
- **Opcional, comparação:** peça 3D inteira em PETG, 285 x 187 mm, impressora com mesa de 300 mm.

## Recomendação

Começar a bancada com o **híbrido**. Se houver uma impressora de 300 mm à mão, imprimir também a
peça 3D inteira e comparar as duas no mesmo tablet com a mesma pessoa. O sanduíche fica guardado
como plano B.
