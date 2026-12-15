# Espiral Love

![Espiral Love](preview.png)

A frase **"te amo"** é escrita milhares de vezes ao longo de uma espiral que nasce no ponto do beijo e cresce para fora. Cada palavra escrita revela um pedaço da imagem, até que a espiral inteira forma um casal se beijando, em tons de vermelho com brilho.

Tudo está em um único arquivo, `EspiralLove.java`, feito só com Java puro (Swing/Java2D). Não precisa de bibliotecas externas, imagens ou vídeos: a imagem do casal vai embutida no próprio código.

---

## Requisitos

- **Java 11 ou mais recente**, com JDK instalado (para ter o `javac`)
- **FFmpeg** (opcional, só para montar o MP4 e o GIF)

Para conferir:

```bash
java -version
```

## Como executar

Dentro da pasta do projeto:

```bash
javac EspiralLove.java
java EspiralLove
```

Ou, sem compilar antes (Java 11+):

```bash
java EspiralLove.java
```

Uma janela abre com a animação, que se repete sozinha.

### Teclas

| Tecla    | Ação                       |
|----------|----------------------------|
| `Espaço` | pausa / continua           |
| `R`      | recomeça do início         |
| `S`      | salva a tela atual em `capture.png` |
| `Esc`    | fecha a janela             |

---

## Exportação

### PNG

Salva um quadro em `preview.png`. O número é o segundo da animação (sem número, usa o final):

```bash
java EspiralLove --png 12.9
```

Durante a animação, a tecla `S` salva o que está na tela em `capture.png`.

### Quadros

Salva a animação inteira (19 s, 570 quadros a 30 fps) na pasta `frames/`:

```bash
java EspiralLove --frames
```

### MP4

Com os quadros gerados:

```bash
ffmpeg -framerate 30 -i frames/frame%04d.png -c:v libx264 -crf 18 -pix_fmt yuv420p espiral.mp4
```

### GIF

```bash
ffmpeg -framerate 30 -i frames/frame%04d.png -vf "fps=20,scale=720:-1:flags=lanczos,split[a][b];[a]palettegen[p];[b][p]paletteuse" espiral.gif
```

O GIF fica grande (cerca de 20 MB). Para um arquivo menor, troque `scale=720` por `scale=480`.

---

## Linha do tempo da animação

| Tempo        | O que acontece                                                   |
|--------------|------------------------------------------------------------------|
| 0 – 0,5 s    | tela escura                                                      |
| 0,5 – 13 s   | a espiral é escrita do centro para fora, revelando o casal       |
| 13 – 16 s    | aproximação lenta no beijo                                       |
| 16 – 19 s    | a imagem final fica parada                                       |
| 19 s         | recomeça                                                         |

Um ponto luminoso acompanha a ponta da espiral enquanto ela é escrita, como se fosse a caneta.

---

## Como funciona

### 1. A imagem do casal

No final do arquivo fica a constante `BEIJO`: uma imagem de **120×90 pixels** em RGB, codificada em Base64. No `setup()` ela é:

1. decodificada e ampliada 4× (480×360) com interpolação bicúbica;
2. convertida em luminância (tons de cinza);
3. suavizada levemente, para tirar o serrilhado;
4. realçada (*unsharp mask*), para destacar olhos, nariz e boca;
5. normalizada pelos percentis de 8% e 98%, para usar todo o contraste;
6. pintada em uma paleta de vermelho → laranja → rosado, do escuro para o claro.

O resultado é guardado em `TR`, `TG` e `TB` (vermelho, verde e azul de cada pixel da tela). Ele **não aparece direto**: funciona como um molde que as letras vão revelando.

### 2. A espiral

As posições das palavras seguem uma **espiral de Arquimedes**:

```
r = a · θ        com  a = PASSO / 2π
x = CX + r · cos θ
y = CY + r · sin θ
```

- O centro (`CX`, `CY`) fica exatamente no ponto onde os narizes se encontram (`KX`, `KY` na imagem).
- Depois de cada palavra, `θ` avança o suficiente para a próxima não encostar nela: `Δθ = (largura da palavra + espaço) / r`.
- Cada palavra é girada para acompanhar a curva (ângulo da tangente: `atan2(cos θ, −sin θ)`).
- A espiral continua até cobrir os cantos da tela. Na resolução padrão são cerca de **1.500 palavras**.

### 3. Revelando a imagem com as letras (estêncil)

Existe uma máscara em tons de cinza (`mask`) do tamanho da tela, que começa toda preta. A cada quadro, as palavras que "já deveriam ter sido escritas" são desenhadas em branco nessa máscara.

A cor final de cada pixel é:

```
cor = cor_da_imagem × máscara
```

Assim, só aparece a imagem onde existe letra. As letras sobre o rosto e o cabelo ficam claras e as das sombras ficam escuras, e é isso que faz o casal surgir.

O ritmo usa uma curva suave (*smoothstep*, função `ease`): começa devagar, acelera no meio e desacelera no final.

### 4. Brilho

Para dar o aspecto de luz, cada quadro:

1. reduz a imagem para 1/4 da resolução;
2. aplica um desfoque gaussiano;
3. amplia de volta com interpolação bilinear e soma por cima das letras.

Calcular o brilho em resolução menor deixa tudo bem mais rápido. As linhas são processadas em paralelo (`IntStream.parallel()`) para aproveitar todos os núcleos do processador.

### 5. Aproximação final

Depois que a espiral termina, a imagem é ampliada aos poucos até 1,14× em direção ao beijo.

### 6. Janela

- Uma thread separada gera os quadros a cerca de 30 por segundo, sempre pelo tempo real, então a velocidade é a mesma em qualquer computador.
- A janela se ajusta ao tamanho da tela e mantém a proporção da imagem.
- Dá para redimensionar a janela à vontade.

---

## Personalizando

Tudo fica no topo do arquivo:

```java
static final double RES = 1.2;          
static final String PHRASE = "te amo"; 
static final double DUR = 16, T_DRAW0 = 0.5, T_DRAW1 = 13.0, HOLD = 3.0;
```

| Constante  | O que faz                                                  | Padrão          |
|------------|------------------------------------------------------------|-----------------|
| `RES`      | escala da resolução (`1.0` = 1080×900, `1.2` = 1296×1080)  | `1.2`           |
| `PHRASE`   | texto escrito na espiral                                   | `"te amo"`      |
| `T_DRAW0`  | quando a espiral começa (s)                                | `0.5`           |
| `T_DRAW1`  | quando a espiral termina (s)                               | `13.0`          |
| `DUR`      | fim da aproximação final (s)                               | `16`            |
| `HOLD`     | tempo com a imagem parada antes de repetir (s)             | `3.0`           |
| `PITCH`    | distância entre as voltas da espiral                       | `15 × RES`      |

Dicas:

- **Mais nitidez:** aumente `RES` (ex.: `2.0`). Fica mais pesado: se a animação travar, volte para um valor menor.
- **Outra frase:** troque `PHRASE`, por exemplo `"amor"` ou `"eu te amo"`. Frases mais longas deixam menos palavras na espiral e a imagem fica menos detalhada.
- **Mais rápido ou mais lento:** mude `T_DRAW0` e `T_DRAW1`, e mantenha `DUR` maior que `T_DRAW1`.

---

## Estrutura do código

| Parte                  | O que faz                                                    |
|------------------------|--------------------------------------------------------------|
| constantes             | resolução, frase, tempos, posição do beijo                   |
| `blur()`               | desfoque gaussiano separável (horizontal + vertical)         |
| `setup()`              | prepara a imagem colorida e calcula todas as posições da espiral |
| `resetMask()`          | limpa a máscara das letras (usado ao recomeçar)              |
| `frame(t)`             | gera o quadro do instante `t` em segundos                    |
| `main()`               | exporta (`--png`, `--frames`) ou abre a janela, liga as teclas e inicia a animação |
| `BEIJO`                | imagem do casal (120×90, RGB em Base64)                      |

---

## Estrutura do projeto

```text
EspiralLove/
├── EspiralLove.java
├── preview.png
├── README.md
└── .gitignore
```

---

## Problemas comuns

- **`javac` não é reconhecido:** instale o JDK (não só o JRE) e confira se ele está no `PATH`.
- **A animação está travando:** diminua `RES` para `1.0`.
- **As letras aparecem com outra fonte:** o programa usa *Consolas*; se ela não existir no sistema (Linux/macOS), usa a fonte monoespaçada padrão. Funciona igual.
- **`ffmpeg` não é reconhecido:** instale o FFmpeg e confira se ele está no `PATH`. Ele só é necessário para o MP4 e o GIF.
