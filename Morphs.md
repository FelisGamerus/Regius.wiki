A **morph** is a specific pattern, color, etc that a python can exhibit based on its genetics. <br><br>
When two or more morphs are combined, the resulting python will generally look different than a python with only one of the morphs.
<br><br>
![12 different ball pythons with different morph combinations](https://github.com/FelisGamerus/Regius/blob/main/.github/wiki/morphs.png)

## Dominance:
A **morph** has one of three **dominance types**:
* *Dominant*: Only one copy of the gene is needed for the morph to be expressed. (Example: pinstripe)
* *Incomplete dominant*: Only one copy of the gene is needed for the morph to be expressed, but if two copies are present, the morph will be expressed differently in the **super form**. (Example: pastel)
* *Recessive*: Two copies of the gene are needed for the morph to be expressed. (Example: albino)

## Inheritance:
During the breeding process, one gene for each locus (Where the genes are located and what morph(s) they control) is taken from each parent and combined to form the genetics for the baby python. The possible results of pairings for one or more specific loci are often represented through a Punnett square.
<br><br>
![A Punnett square for the potential offspring of two heterozygous pastel ball pythons](https://github.com/FelisGamerus/Regius/blob/main/src/main/resources/assets/regius/textures/patchouli_images/punnett_square_incomplete_dominant.png)

## Summoning:
To summon a ball python with a specific morph combinations, enter the following command: <br>
`/summon regius:ball_python ~ ~ ~ {Genotype:*Genotype goes here*}` <br>
For example, to summon an albino ball python, you would enter <br>
`/summon regius:ball_python ~ ~ ~ {Genotype:albino}` <br>
or, for a lemon blast (Pastel + pinstripe), enter <br>
`/summon regius:ball_python ~ ~ ~ {Genotype:pastel_pinstripe}` <br><br>
To summon a python with 1 copy of a recessive gene, add `-het` to the end of a morph (e.g. `albino-het`). To summon a python with 2 copies of a dominant or incomplete dominant gene, add `-super` to the end of a morph (e.g. `pastel-super`). <br><br>
**IMPORTANT:** The data for the genotype MUST be in alphabetical order, and MUST have each morph separated by a single "_", otherwise you will either not summon a python, or it will be missing its texture! 