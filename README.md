# Forward on Mythic

Our mechanics aim to be legally distinct from MTG, since that's the only part of their IP that we can't tread on.

Mythic is being unveiled in the wake of unprecedented IP dilution and "card slop" from competing franchises - I wish to play my favorite engine builder, without having to navigate a sea of random cartoons and blatant advertising.

As someone who works with AI regularly, I've also begun noticing "ability cannibalism", generative reproduction of existing mechanics in slightly novel ways - at the expense of actual creative card design. You don't notice it until someone points it out to you - then you see it everywhere.

The sum product of these issues is a canary in the coal mine for soulless mass-profiteering of a previously beloved franchise.

![My Image](./images/oasis.png) ![My Image](./images/prophet.png)

*(Cards in the demo may differ from the alpha for balance reasons)*

I am only one person. I made the decision early to appear professional, rather than struggle-bussing through a hobby that I was inexperienced at. To do the art myself would've taken 6 months. Here, it took ~1 week. Most AI art produced was terrible, and it required considerable patience to deliver what you see here. I appreciate everyone's understanding.

I will be spending some free time updating the template to appear less "magicky".

-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------

### Fixing competitive TCGs

Mythic is an attempt to fix the existing issues that games like Magic the Gathering have been ignoring for decades. 

Getting mana flooded is a thing of the past - lands are converted to resources, which are completely optional to include in your list. Decks can easily run only basic resources (which start in play) and never bat an eye.

Getting mana screwed is also not an issue anymore - any card can be converted into power generation, and technology resources allow you to store power between turns if you trip on tempo.

Late game tends to focus on card draw, and even if you get unlucky and run out of cards, there are plenty of high-tier resource combos to keep you occupied.

I hope you all enjoy the brew.

-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------

# Abridged rules for Mythic

If a card alters the rules of the game, the card's effect takes priority over the rules stated here.

### Setup

Each player must bring a pre-built deck containing 50 cards. These decks may include at most 4 copies of any single card, which is determined by its card name.

To start the game, players may choose who goes first. We advise rolling dice for it. Turn order is always clockwise.

Each player starts with life equal to the value indicated on your starting/basic leader (30).

All of your starter/basic resources begin in repose (tapped). If you are the first player, also increase your leader's exhaustion by 1 (meaning it won't recover like usual on the first turn of the game).

Each player draws 7 cards to begin. If you dislike your starting hand, you can mulligan, which means shuffling it back into your starting deck and drawing 7 replacement cards. If you accept your new starting hand, then for every mulligan beyond the first, you must then put that many cards from your hand on the bottom of your deck.

-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------

### Phases

You don't draw cards at the start of your turn. This ability is instead tied to your leader.

Player's Turns have five phases. nicknamed "morning", "dawn", "noon", "dusk", and "night". These names help shorten rules text.

```
1: Morning - aka Start of Turn phase

	1a: Refresh step --
	
		All cards resume default rotation, ready to act again. Any cards with refresh will have their stock counters set to the highest available value of refresh from all available refresh abilities. Any cards or resource pools with stockpile will have their counters increased by the sum of all stockpile values they have.
		
	1b: Trigger step --
	
		Here's a step for all other, non-power triggers.
```
```
2: Dawn - aka 1st Main phase -- The first time players can play cards or respond to abilities. Players may play "Standard" spells, and units, only during one of their own main phases unless otherwise stated.
```
```
3: Noon - aka Combat phase

	3a: Attackers -- Players may rotate any number of deployed units to indicate that they are attacking.
	
	3b: Defenders -- Any players being attacked may assign any number of blockers to each attacking unit.
	
	3c: Damage -- The attacking player chooses the order and magnitude that damage is assigned. All possible damage must be assigned if able, but players can choose to distribute damage in nonlethal amounts.
	
		3c+: Post-Damage -- Still in the damage phase, creatures will die and their abilities may trigger.
```		
```
4: Dusk - aka 2nd Main phase -- The current player gets another chance to play standard speed cards.
```
```
5: Night - End of Turn - "Temporary" effects will end after all players pass on initiative in this phase. Then the next player in clockwise order takes a turn.
```

Card's will reference YOUR morning by saying "On refresh". Otherwise, they will say "On each player's refresh" or "Every morning".

-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------

### Initiative, and the clash.

This section is nearly identical to MTG (priority and the stack), and can be skipped over by veteren players. 

Initiative, sometimes called "priority" by veteran TCG players, means that the current player always gets the initiative first for every one of their own phases. If they pass, the initiative passes clockwise until all players have chosen not to respond. You can shortcut this process at any time by suggesting all players skip to some later step (example: "Skip to combat?" or "End turn?"), at which point opponents can choose to object to this suggestion or accept the shortcut.

"The clash" is a system for deciding which overlapping spells and effects resolve, and in what order.

Playing cards is typically done at Standard speed. This means that it must be your turn, while you have priority, and while the clash is empty, in order for you to play that card or activate the ability. Abilities are "quick" by default, as are some spells. Quick-speed actions require only that you have the initiative to play.

If an ability would trigger, and there aren't conditionals preventing its activation, it does so. Abilities are Non-Card Effects, but they still have to resolve, which functions identically to how cards would. Players may respond to them with cards or abilities of their own if they wish to interfere. Multiple unresolved effects resolve in first-in, last-out order - once all players are done responding, the most recently added spell or ability will resolve first, continuing down the line to the oldest one.

-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------

### Resources

This section is the new part.

![My Image](./images/board.png)
*(I find the above setup to be the easiest way to handle repose, cooldown, and stockpile. Everyone develops their own system.)*

Each player starts with 3 resources in play - they will be either "starter" or "basic" resources, both of which are Tier 0, which function identically. Starter and basic resources are static, and cannot leave play or be destroyed. The starter resources are designed to smooth gameplay out for drafts and for games with awkward outliers and unlucky streaks that the player encounters.

Basics get rid of the training wheels, but they also trust the player to build more consistent and reliable decks to make up for the difference.

Starter resources are openly distributed, and freely available to use for limited events, but basic resources still need to be pulled during draft to include them.

All resources are unique, meaning that if you deploy a resource with the same name as another one of your resources, the original will be destroyed to make room for it.

These resources are the start of your 3 resource "pools". Resource pools act together as one card - they share actions, repose state, counters, etc.

The three resource types (and therefore pool types) are "estate", "technology", and "leader".

Leaders typically draw cards or interact with the battlefield in some way. They also have a leadership value - you gain that much life when they are deployed.

Technology has reserves that can be banked and cached in later for power, cards, damage, or any number of other effects.

Estates provide consistent, renewable, easy-access to "power" (called mana elsewhere). There are presently 3 distinct flavors of power - sand (orange), gunpowder (purple), and frost (blue). There is also generic (colorless) power.

Held power vanishes at the end of each phase, so it is advised that if you convert your stock reserves into power, that you use it immediately.

## Resource Tiers

Resources must be played in order, similar to TCG's like Pokémon. A Tier 2 resource cannot be played if you have not yet played a tier 1 resource. The order is "Starter/Basic -> Advanced -> Elite -> Divine"

-----------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------

### Other subtle differences

Mythic uses attributes to track stat changes. Deployables can usually only have a single counter of each type - you cannot give a unit two flight counters. Attribute counters however, can scale infinitely high.

If an effect doesn't specify a value, that effect's value is 1 unless otherwise stated on the card. Example, to "increase a unit's might" is to add 1 might counter to it, which gives it a permanent +1/+1.

Some cards mention gaining effects "temporarily" which means "until night's end", aka "until the end of this turn".

Consume = exile = removed from game (because there are no bones left to bury in the graveyard).

If a player reaches 100 life, they win the game. Runaway life gain is degenerate, and the game should conclude before it becomes unfun.

-----------------------------------------------------------------------------------------------

Enjoy, I am looking forward to any feedback that I receive.

And don't forget to bring extra dice!
