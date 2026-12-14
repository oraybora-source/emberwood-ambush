# EMBERWOOD AMBUSH — Design Contract

Isometric tactics diorama: a lantern-lit forest camp ambushed at dusk.
Four heroes hold a clearing against six bandits and their boar brute.
Chosen design A (14 Dec 2026). Palette: teal-green 60 / brown-cream 30 /
amber-orange 10. Gameplay language: blue = move, red = attack, always.

1. **World plate, code grid.** A generated painterly forest plate (tents,
   stream, stone bridge, watchtower, lantern strings, pines) carries no
   grid, units, HUD or text. The isometric grid is drawn by code over the
   clearing with a firm carved-wood edge frame, so tiles stay readable
   and honest over the art.
2. **Living units.** Hybrid raster sprites generated in-session (K1):
   Mira the orange spearwoman, a green archer, a silver shield knight, a
   teal lantern healer; masked bandits (knife, crossbow, variant) and a
   huge boar brute. Faces visible, dynamic poses, idle bobbing, slide on
   move, lunge on attack, fall on death, lantern glow flicker.
3. **One path arrow.** Selecting a hero paints reachable tiles blue and
   attackable tiles red, with exactly ONE white path arrow to the
   hovered/selected tile (the concept art's two ambiguous arrows are
   fixed). Legend on screen: blue = move, red = attack.
4. **Honest numbers everywhere.** Every unit, hero and enemy, shows an
   HP bar with numeric HP/max (hero green, enemy red). The selected-unit
   panel shows name, HP, MOVE, RNG, DMG from the same state — panel,
   bars and damage numbers never disagree.
5. **Complete menu information.** The current phase instruction is
   always on screen (select a hero / click a blue tile / click a red
   target / end turn), plus objective with enemies remaining, turn
   number, turn-order portrait strip (same faces as the sprites), and
   MOVE / ATTACK / WAIT / END TURN buttons. Structured rows, panels at
   the edges, centre playfield never covered.
6. **Real tactics rules.** 9x6 isometric grid, per-unit MOVE and RNG,
   Manhattan ranges, one move + one action per hero per turn, healer
   heals allies in range instead of attacking, WAIT ends a hero's turn.
7. **Enemy phase AI.** After END TURN, each living enemy moves toward
   the nearest hero within its MOVE and attacks if in range, animated
   in turn order; damage numbers show exactly what was dealt.
8. **Finite map, clear ends.** Win when all six enemies fall, lose when
   all heroes fall; victory/defeat panel with turns used, battle log,
   and restart (button + R). No endless mode.
9. **Controls.** Mouse click to select/move/attack, keyboard: Tab cycle
   heroes, arrows/WASD move cursor, Enter confirm, M/A/W actions,
   E end turn, R restart, H help. Desktop Chrome, static, no network.
10. **Deterministic screenshots.** `?shot=1..4` scripted states (cover
    attack on the brute, move tiles + path, enemy phase, victory log)
    render the real game at 1280x720; each screenshot <= 262144 bytes.
