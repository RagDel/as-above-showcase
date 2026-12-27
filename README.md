# As Above

**A pixel-art incremental game about evolution. You begin as one atom. You end as the universe. Then there is something after that.**

![All 26 forms, from the atom to the universe, seen through the lens](assets/evolution.gif)

You look through a lens at a single being. Touch it, gather energy, grow it, and when it is ready, evolve. The lens pulls back, and everything you were becomes one small part of what you are now: an atom inside a molecule, a cell inside a body, a city inside an age, a star inside a galaxy.

**26 forms · 156 upgrades · 3 progression trees · 37 orders of magnitude in size · about eight hours to the ending**

## 26 forms, one unbroken climb

![The 26 forms of the game as pixel art](assets/forms.png)

Each form has its own animated scene, population and upgrades. New rules arrive one at a time, when the story of life calls for them: mutations drift past the first organisms, ants bring workers, the Stone Age brings fire, and the Ice Age brings giants.

## Numbers with a life of their own

The first evolution costs about a thousand energy. The last costs more than **10¹²⁹**. Between them is a layered economy in which every system feeds another:

$$
\text{energy per second} = \left( \frac{\text{base} \cdot 2.6^{\text{form}} \cdot \text{upgrades} \cdot \text{synergies} \cdot \text{genes}^{\gamma} \cdot \text{stars} \cdot \text{population}}{\text{entropy}} \right)^{1+\kappa} \cdot \text{fire} \cdot \text{mutation}
$$

- **Synergies compound.** Energy can grow with your population, with every upgrade you own, with each form you have taken, and with the energy you have already earned.
- **Populations behave like populations.** They surge, slow down and settle at what their world can carry.
- **Progress has a price.** From the Industrial Age you climb the Kardashev scale and choose between extraction, expansion and harmony. The first two pay more and create entropy, which eats into everything.
- **The laws can bend.** Late in the game, upgrades change the exponent itself, and even the speed of time.

The pace was tuned by simulation: ten bots with different play styles and attention spans played the whole game, and their times guided the prices.

## A tree of life, and two beyond it

![The Tree of Life nearly in full bloom, at the scale of the universe](assets/tree-of-life.png)

| | What grows there | What it costs you |
|---|---|---|
| **Tree of Life** | 156 upgrades in seven branches: Metabolism, Mutation, Reproduction, Survival, Society, Mind and Machine | Energy, lost with each life |
| **Genome** | 29 inherited traits, from instinct to ancestral memory | **Extinction:** give up the body, keep the genes |
| **Cosmos** | 14 changes to the laws of nature | **Ascension:** give up the genes, keep the stars |

The Tree of Life grows outwards from the being at its centre, and every new form opens new buds. Along the way, **eleven crossroads** ask what kind of life this is: one of expansion, survival or cooperation.

![A crossroads in the Ice Age: Hunters, Gatherers or Dreamers](assets/crossroads.png)

## Pixel art, kept honest

![The Ant Society, with a mutation drifting past](assets/ant-society.png)

Every scene lives on a true **128 × 128** pixel grid with a single **44-colour palette**: no blur, no smoothing, no mixed pixel sizes. Quiet, luminous things in deep darkness, somewhere between a museum specimen and deep-sea footage. The lens changes with you, from brass microscope to star-chart telescope.

## About this repository

*As Above* is made with **Godot 4** and runs on Windows and in the browser. This is a showcase: the images come from the game and its own artwork, while the source code and playable builds remain private.
