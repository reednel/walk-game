# Walking
 
## Mechanics
 
- You make progress in-game by walking/running in real life
- Hamlet
  - There's a cast of stable characters that stay in the hamlet: blacksmith, healer, priest, carpenter, etc
  - You improve the hamlet by spending resources acquired on quests.
  - Multiple players can contribute to the same hamlet.
- Quests
  - RPG Mode
    - Play as you walk, like a choose your own adventure audiobook.
    - A few buttons pop up when you have a choice to make, but mostly you listen and the phone stays in your pocket.
    - Could have scenarios where 2 or more people (walking together) need to make decisions together, to make it a shared/conversational experience on a walk.
  - Passive Mode
    - For making progress when you're being active but don't actively want to play the game.
    - As you move, you'd accumulate 'scenario points'
    - When you want to play, you'd take your character on quests with abbreviated scenarios
    - Would need to be flexible on spending those. The player shouldn't have to pre-commit to taking a certain character out for the duration of the quest
  - There need to be lootbox-style gambling incentives. Maybe scenarios are one-to-one with 'lootbox payouts', or at least have a clear correlation.
  - Raids: alternate quest style where you have a 1-day or 1-week deadline to build up whatever prep resources you can, then use that to go as far as you can on an offensive raid. Higher cost, higher reward, and can be communal.
- Playable Characters
  - You don't have a single PC, but many of different stats, who die permanently when they die
  - PCs find their way into the hamlet, or you may meet them out on quests
  - Sustaining the PCs could require resources/infrastructure, to make that another resource to manage, so you don't want to invite just any low-stat trash into your hamlet.
  - When a PC dies on a quest, that could lower morale or something--some tradeoff to dis-incentivize churning through a lot of low-stat PCs
  - They can be outfitted with different gear (found on quests), and better gear, which is lost when the
- Areas
  - There should be a bunch of areas as base settings for quests: mines, dark forest, watermill, uhh...light forest, etc.
  - The area affects the type of resources you'd find on quests, encounters with certain creatures, general danger level
- Thoughts
  - Figure out the breakdown between the full, spoken scenarios of RPG Quest Mode vs the abbreviated (likely text-only) scenarios you'd spam after Passive Quest Mode.
  - Quests don't have to imply adventure or narrative intrigue. Farming, deforesting, mining
 
## Technology
 
- Webapp base, probably.
  - 2D still models for everything, should be achievable.
  - Native mobile apps could come later, if we get there.
- FOSS, self-hosted first. The game is designed to be played solo or with a few friends, no CoC-style global gameplay.
- Use Github
- Zensical docs
- Architect it such that the creative content (art, scenarios) are decoupled from the code and gameplay logic.
  - Scenarios may also be broken into parts, such as
    - The leadup as the setting is described ('the crows go quiet as you push through the overgrown thicket into a moonlit clearing')
    - Description of the PC ('sweat dripping...', 'sword shaking in hand...')
    - The reveal of the event/encounter ('8 beady eyes glimmering in the moonlight...')
  - Instead of writing fully custom scenarios, write peices that can be recombined as it makes sense. Certain snippets only describe a giant spider, which is only found deep in a dark forest area, but a thicket and clearing could be in several areas, and you could find many things there.
  - This would require a categorization/tagging system, so when you write something, it can be picked up by the game as, for example a Setting snippet available to any Dark Forest or Light Forest area.
  - We'd have to take care to keep the template from getting too formulaic/predictable.
  - Maybe a better approach would be to have scenarios as fully-packaged, custom units; but still take a programmatic approach described above to generating the outlines for each. Then there can be more polish/quality control, but still keep the numbers up. This would give the multiplicative base, without becoming too formulaic or introducing jank with sentences that don't naturally follow, etc.
  - Even in that case, scenarios would need to be tagged, and hold variables for difficulty range, loot types, etc.
- Similarly, gameplay parameters that are centrally editable, as balance will likely take time.
- Roll up to hackathon day with a webapp/docs/CI scaffolded, and a clear list of areas that need work and how to work on them.
- I'm not sure how good AI is at speaking... Probably wouldn't be that painful to record the scenarios ourselves, train up in voice acting a bit.
- MVP
  - The core gameplay loop matters most.
    - A hamlet with buildings that can be built/improved
    - A few areas you can delve into on a quest
    - A few scenarios you can get while questing, and reward mechanism
    - A way to convert resources into upgrades
    - A mechanism to ingest your data
  - Graphics matter very little for MVP, beyond having the visuals necessary to function.
  - The extended scenarios could be added and endlessly expanded later. This brings its own set of difficulties:
    - Integrating with your live workout, possibly a seamless handoff between it and your other audio.
    - A lot more written content, and all vocalized too.
    - Special care for the mobile, real-time experience (quest selection needs to be quick and easy).
  - For testing, we need a mechanism to simulate walking.
- Integrations
  - Strava API?
  - Apple Health...somehow?

