# MaskedPlus 🎭

Take the mask off a dead Masked. Every player should have the mod; the mask drop and its value come from the host, and everyone should use the same hide settings.

## FEATURES
- **The mask comes off.** When a Masked dies, the mask falls off its face and drops as a real mask you can sell. It's the one it wore: a smiling Masked drops a **Comedy** mask, a sad one drops a **Tragedy** mask
- **Bodies come back.** If the Masked was one of your crewmates, their own body drops where it died, without the mask on. It's the same body the game hid when they turned, so there's never a second copy of the player
- **Hide behind a mask.** Hold a Comedy or Tragedy mask up to your face and enemies ignore you, even right next to you: they don't see you or chase you. But **touch one and it knows**: it attacks like it normally would (a Nutcracker kicks you, a Forest Keeper grabs you) and keeps seeing you for 10 s. Holding a mask up too long still does what masks do
- No revive (use MirageRevive for that)

## CONFIG ⚙
```BepInEx/config/Miles.MaskedPlus.cfg```

| Setting | Default | |
|---|---|---|
| Mask / ValueMode | Vanilla | **Vanilla**: the same random value a Comedy or Tragedy mask found as scrap gets (mods that change scrap value per moon apply too). **Custom**: always CustomValue |
| Mask / CustomValue | 52 | Used when ValueMode is Custom |
| Hide behind a mask / Enabled | true | |
| Hide behind a mask / RevealSeconds | 10 | How long an enemy you touched keeps seeing you |

## COMPATIBILITY 🔧
- Don't use it together with TakeThatMaskOff or Zombies' mask/body features: they do the same thing
- Works with MirageRevive

## CREDITS 💛
- **ImpulsiveLad / SillySquad** ([TakeThatMaskOff](https://thunderstore.io/c/lethal-company/p/SillySquad/TakeThatMaskOff/), MIT): the mask drop idea
- **Synaxin** ([Zombies](https://thunderstore.io/c/lethal-company/p/Synaxin/Zombies/)): the body return idea (MaskedPlus has its own code for it)
