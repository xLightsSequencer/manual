# Life

![Icon](<../../.gitbook/assets/image (591).png>)

![Sequencer Grid](<../../.gitbook/assets/image (435).png>)

![Life settings with the default values](<../../.gitbook/assets/effect-life-settings.png>)

The Life effect simulates the Game of Life cellular automation model. One or multiple colors can be used for the effect.

{% hint style="info" %}
From Wikipedia:

The universe of the Game of Life is an infinite, two-dimensional [orthogonal](https://en.wikipedia.org/wiki/Orthogonality) grid of square cells, each of which is in one of two possible states, alive or dead, (or populated and unpopulated, respectively). Every cell interacts with its eight [neighbours](https://en.wikipedia.org/wiki/Moore\_neighborhood), which are the cells that are horizontally, vertically, or diagonally adjacent. At each step in time, the following transitions occur:

1. Any live cell with fewer than two live neighbours dies, as if by underpopulation.
2. Any live cell with two or three live neighbours lives on to the next generation.
3. Any live cell with more than three live neighbours dies, as if by overpopulation.
4. Any dead cell with exactly three live neighbours becomes a live cell, as if by reproduction.

The initial pattern constitutes the seed of the system. The first generation is created by applying the above rules simultaneously to every cell in the seed; births and deaths occur simultaneously, and the discrete moment at which this happens is sometimes called a tick. Each generation is a [pure function](https://en.wikipedia.org/wiki/Pure\_function) of the preceding one. The rules continue to be applied repeatedly to create further generations.
{% endhint %}

The rules above are those of **Type** 0. The other types use different rules, so their patterns grow and die in other ways.

| Option/Settings | Description |
| --- | --- |
| **Cells to start** | How densely the model is filled with cells at the start (0 to 100, default 50). The cells are placed at random. Higher values start with more cells. |
| **Type** | <p>Selects the rules (0 to 4, default 0). "Born" is the number of live neighbors that turns a dead cell into a live one, "lives on" is the number a live cell needs to stay alive.</p><ul><li>0: born with 3, lives on with 2 or 3 (the classic Game of Life)</li><li>1: born with 3 or 5, lives on with 2, 3 or 6</li><li>2: born with 3, 5 or 7, lives on with 1, 3, 5 or 8</li><li>3: born with 3, 7 or 8, lives on with 2, 3, 5, 6, 7 or 8</li><li>4: born with 2, 5, 6, 7 or 8, lives on with 5, 6, 7 or 8</li></ul> |
| **Speed** | Controls the speed at which the pattern and cells live and die (1 to 30, default 10). |
