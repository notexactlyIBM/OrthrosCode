# The dashboard window

What the window (`orthros_gui.py`, with `orthros_bear.py`) does beyond the
dashboard the README describes. The web page at http://127.0.0.1:8770 has none
of this.

## Orthros the bear

Orthros the bear lives in the left third of the chat card.

- **Coming and going.** It walks out from behind the chat box when you come to
  talk, watches you type, ponders while Orthros thinks, acts out the mood of
  each answer, and walks back behind the box after ten quiet minutes.
- **Events.** While it is out it also acts out what Orthros does: a wave as a
  turn or serving starts, proud when work is kept, a sniff at a handover, sad
  or surprised at a failure -- at most once a minute, and never while you are
  typing.
- **Fishing.** About once a day a salmon swims along the GPU graph and the bear
  climbs up to catch and eat it. While you chat, it goes fishing only when you
  ask.
- **Dancing.** Ask it in wild chat and it dances for ten seconds (twerk, the
  gritty, the default dance, the scuba, the twist, the sprinkler, the coffee
  grinder, the thriller) or does a backflip. With `dance_music` set in
  `orthros.json`, each dance starts on the first beat of a random song from
  that folder.
- **Glow.** Its lines glow more the busier the card is.

## The rest of the window

- **GPU picture.** Double-click it for it full screen, on the monitor the
  window is on.
- **Divider.** The divider between the window's two halves can be dragged. It
  stays where you leave it, as a share of the width, through new window sizes
  and restarts (`.orthros-window.json`). Neither half can be dragged or
  squeezed below a usable width.
- **A and B's cards.** On the Operate tab, one above the other, while Evolve is
  picked. On the Diagnostics tab, side by side, in the other modes.
