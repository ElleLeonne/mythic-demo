# Comprehensive Terminology Definitions

A note - Many decisions here are made to increase how densely mechanical information can be communicated. We acknowledge this may make onboarding new players more difficult. If you have friends who have never played MTG, consider asking their opinion on how difficult it was to learn Mythic for the first time. The feedback on this is of interest to us.

turn -- A single player's turn, as laid out above.

temporary -- An effect that expires at the end of the current player's turn.

round -- The entire period between a player's previous and next "Start of Turn" phases. There is no "universal" round, only relative rounds for each player.

refresh -- Refers to the start of one's turn (On refresh/when refreshed). There is also an ability Refresh, which is always capitalized.

non-card deployables -- Sometimes an effect doesn't use the word "card". You can write the stats on a piece of paper, and there are non-card promo prints as well. NCD's are identical to tokens in MTG, and they cannot be included in your initial 50 card deck.

deployed -- Any cards or Non-card deployables's that are currently in play, minus T0 resource cards.

play -- Playing a card means revealing it, paying its cost, and putting it in the clash.

cards in play -- Deployed units and deployed resources.

discard -- "discard" is a cost or an effect, asking you to put a card from your hand directly into your grave without playing it. If a number is not specified, it is 1 card. "when you discard" is a triggered ability that happens when a single effect causes you to discard one or more cards.

ability -- Abilities are activated or static text on cards that alter normal gameplay.

card cost -- The resource symbols on the upper right-hand corner of a card.

ability cost -- Anything before the colon ":" on an ability, which must be paid to play the ability.

act/action -- To "act" means to attack or to use an action symbol (currently a circular clockwise arrow) as part of an ability's cost. Both rotate the card.

recover -- To return a deployable to its upright position WITHOUT refreshing it, sometimes called "untapping" (currently a circular counter-clockwise arrow) 

repose/in repose -- A card that is already turned 90 degrees, sometimes called being "tapped".

fetch -- Search your deck for a card with the stated conditionals, reveal it and put it into your hand, then shuffle. You MUST reveal a fetched card, even if there are no conditionals. You can fail-to-find and put nothing in your hand.

flat footed -- Deployed units are flat footed, and can't act on the turn they enter.

resource pool -- There are three resource card types - "Estate", "Technology", and "Leader". Each type pools their cards so that they act like a single card together, sharing all abilities, counters, and rotation state. For example rotating an Estate will rotate all of your Estate cards.

counters -- Dice or tokens that the game uses to track certain abilities. If a counter bestows an ability (eg: flight counter), that unit loses the ability along with the counter.

count -- Example: A card's "stock count" is the number of stock counters on that card.

deny -- The act of countering a spell or unit, putting it into your grave instead of in play. (we use "counters" too much elsewhere)

yield count -- Yield is currently owned by the player and not the estate pool, to keep dice management easier.

attack -- To act and turn the card or NCD sideways, signifying they are joining combat.

attacking -- The state of being in combat.

raid -- to perform the Raider ability, 

destroy/kill -- To move a card from the battlefield to the grave.

--------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------

### Effects
   Effects are not attributes - cards may only have a single counter for normal effects.

generic - Keyword abilities each have an implied, unspoken counter (flight counter, raider counter, etc) that bestows that ability.

frozen - Ice counters prevent units from attacking, defending, or activating abilities. Frozen cards must be set aside, face down by default - and cannot be played - they are still in your hand. You may pay 2 generic resources at any time to remove an ice counter from our own cards. You can also look at them at any time.

polymorph - A generic token to track temporary transfiguration effects. The card will inform you of the effect in question.

### Attributes
  If a card increases or decreases a special attribute by an unspecified amount, that value is 1. You can increase attributes from 0 to 1.

stock - Stock counters are used by refresh and stockpile to indicate how much production that deployable has remaining.

timed - Timer counters prevent cooldown abilities from being used. Remove one timer counter from each card/pool at the start of each of your mornings.

might - For each might counter on a unit, it gets +1/+1.

heroism - For each heroism counter on a unit, ALL units gets +1/+1.

decay - For each decay counter on a unit, it gets -1/-1.

exhaustion - If this deployable would refresh, remove an exhaustion counter instead - even if it's not in repose.

yield - Yield tracks how much you've developed your estate. It's tracked on the player, to avoid confusion with stock counters on the estate pool.

--------------------------------------------------------------------------------------------------------------
--------------------------------------------------------------------------------------------------------------

# Comprehensive Ability Definitions
### Note: Sometimes cards will conjugate ability names (example: Using "aggression" and "aggressive"). This is normal, and acceptable for syntax and text box length. An "aggressive" card is a card that has the ability "aggression".

Stockpile X -- At the start of each turn, add a stock counter to this. In the event of multiple stockpile abilities, sum all instances of stockpile together to get a singular X value. Stockpile triggers happens instantly, and cannot be responded to.

Refresh X -- At the start of each turn, your highest value refresh triggers for each of your cards/pools. If its stock count is lower, set the card's stock count to this value. Refresh triggers also happen instantly. If a card has both Refresh AND Stockpile, you choose the order that they apply in.

Produces <some effect> -- Shorthand for "Remove a stock counter: <perform some action>". Stock counters come from refresh and stockpile. If the only thing produced is a resource, then this can't be responded to. Producing 1 card means the ability's controller draws a card.

Production <optional value> - <some effect> -- The same effect as "produces", but can also have a numerical value. We also sometimes use this conjugation for grammatical flow.

Aggression -- Cards with aggression ignore flat footed. They can rotate and attack on the turn they deploy.

Cooldown -- Cooldown abilities are only available for cards in play (deployed and/or basic resource cards). An ability with cooldown cannot be used if the card has a timer counter on it. If a number is not mentioned, the value is 1 by default.

Consume -- To remove from the game, skipping the grave.

Raid -- To raid, remove one stock counter from the defending player's Technology supply if able. Regardless of 	whether this was successful, you then add a stock to your own.

Raider -- When dealing direct damage, a unit with raider attempts to remove one stock counter from the defending 	  player's Technology supply if able. Regardless of whether this was successful, you then add a stock 	  	  token to your own Technology supply.

Ranger -- Creatures with ranger don't take damage from other creatures if those creatures are defending.

Reanimate -- To return a unit card from any grave to the battlefield. If the card is no longer a unit, reanimate 	     will fail.

Feral -- Creatures with feral may only be blocked by two or more units.

Flight -- Creatures with flight may block and be blocked only by other creatures with flight.

Exploit -- To exploit is to move a resource card from your hand to your grave as part of paying an ability cost. If a card has Raze, it can be used from your hand by discarding it for its own cost.

Vampiric -- Creatures with vampiric restore your life as they deal damage. This happens instantaneously, and is not a trigger - if you would take lethal damage and vampiric would save you, it does and you don't lose yet.

Villainous -- If a player with villainous would participate in lethal damage against a non-villainous opponent, all non-villainous opponents lose the game instead. If the last villainous player loses, all non-villainous players win the game simultaneously. Villainous players can betray each other without consequences. This has no effect in two-player games.

Standard -- This ability or spell may only be used at standard speed (On your turn, during dawn or dusk, while nobody is waiting on another spell or ability to resolve).

Ascension -- To win the game via divinity, usually by having 100 life.

Advanced Resource -- This has no effect as an ability, and is the designer program's trigger to print the reminder text on introductory product.

Elite Resource -- This has no effect as an ability, and is the designer program's trigger to print the reminder text on introductory product.
