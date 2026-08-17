To summon a ball python with a specific morph combination, enter the following command: <br>
`/summon regius:ball_python ~ ~ ~ {Genotype:*Genotype goes here*}`

For example, to summon an albino ball python, you would enter <br>
`/summon regius:ball_python ~ ~ ~ {Genotype:albino}` <br>
or, for a lemon blast (Pastel + pinstripe), enter <br>
`/summon regius:ball_python ~ ~ ~ {Genotype:pastel_pinstripe}`

To summon a python with 1 copy of a recessive gene, add `-het` to the end of a morph (e.g. `albino-het`). To summon a python with 2 copies of a dominant or incomplete dominant gene, add `-super` to the end of a morph (e.g. `pastel-super`).

### IMPORTANT:
**The data for the genotype MUST be in alphabetical order, and MUST have each morph separated by a single "_", otherwise you will either not summon a python, or it will be missing its texture!** <br><br>
![An improperly-summoned ball python with a missing texture](https://github.com/FelisGamerus/Regius/blob/main/.github/wiki/missing-texture.png)