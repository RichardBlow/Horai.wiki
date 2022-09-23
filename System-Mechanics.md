<html><body>
<!--StartFragment--><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" id="docs-internal-guid-4c6ceb05-7fff-6e4c-1a18-54b18e90e0a3"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Attack level-</span></p><p dir="ltr" style="line-height:1.38;text-indent: 36pt;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Determines hitstop (a moment where the game freezes motion to emphasize a hit) and hitstun (how long a struck player is inactionable) for an attack.&nbsp;</span></p><br /><div dir="ltr" style="margin-left:0pt;" align="left">

Attack Level | Hitstop | Hitstun | CH hitstun(WIP) | Blockstun
-- | -- | -- | -- | --
0 | 11 | 12 | 16 | 8
1 | 12 | 14 | 18 | 10
2 | 13 | 16 | 20 | 12
3 | 14 | 18 | 22 | 14
4 | 15 | 20 | 24 | 16

CH- Counter hit. Occurs when a player is struck during the startup of their own attack.

Guts- A system of scaling damage reduction that increases the lower a player’s HP becomes.
An example for a character with 0 guts is below:

HP% | 1 | .9 | .8 | .7 | .6 | .5 | .4 | .3 | .2 | .1
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Scaling | 1 | .95 | .9 | .85 | .8 | .75 | .7 | .65 | .6 | .55

Canceling scheme: Attacks can cancel their recovery into other attacks following this order: heavy>medium>light>special. While you can always go down this order, it is impossible to go back up, or to cancel an attack into itself.

Throw- forward OR back+L. An unblockable, low-reward attack designed to beat blocking.

IB- Instant block. Start blocking 8 frames or less before an attack hits. Negates all pushback.

PB- Push block. Hit attack button 8 frames after blocking an attack. Eats a smidge of meter. Increases pushback.

IPB- Instant push block. Massively increases pushback.

Limit Break- M+H. Instantly renders a player actionable. If done in blockstun, performs an attack. Costs ½ a bar of meter.

Stamina- Resource spent to execute special attacks. Regenerates steadily when not in use.

Super- S+H. An incredibly powerful attack/technique. Costs 1 bar of meter.

Meter- Builds on whiffing shit, getting hit, doing hit… Builds faster the lower life you are. Can be spent on Supers & Limit Breaks. 

Knockback values to store for later:
.05- Max 4 hits from point blank until the victim is pushed out of reach.
.075- Three hits!
.1- Two hits!
.2- 1 hit.
