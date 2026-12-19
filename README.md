# The Ice Castle (OtherGames, Otherside MML) - model files, v8 (boarding, boss moves, gentler stairs, Royal Bath, blue ice)

Every file in this folder lives at the ROOT of the public GitHub repo `dinopawnz/icecastle`, branch `main`.
`ice_castle.html` loads them from https://raw.githubusercontent.com/dinopawnz/icecastle/main/

- ic_*.glb.gz        the castle, built in Blender (meshopt + gzip). `ic_x` = solid, `ic_x_d` = walk-through decoration. `ic_crown` / `ic_crown_d` = the keep above the Great Hall floor (the raid lifts it into the sky)
- ic_col.glb.gz      invisible collision (see-through material, gzip only); the stairs also get invisible ramp boxes in the document itself
- ic_seal / ic_lid   the Great Hall's cage: ice walls for its four balcony doors and the ice sheet over the lift shaft + stair
- icq_*.glb.gz      the raid boss, the Crystal Empress: body + gauntlet hand (Meshy), glacier base, halo ring and blades (Blender)
- icr_*.glb.gz      the raid: arena disc + rim blades, gem platforms, spike floor, red/green/gold markers, lances, wisps, revive beacon + its step, ice cell + private note, rules tablet, banners, life bar
- glc_* / df_*       Otherside glacier models and the optional sky, copied from the deepfreeze repo
- ich_*.glb.gz       the ten ice sculptures generated on Meshy (dragon, stag, knight, wolf, bear, swan, owl, winged horse, throne, fountain)
- piano_*.mp3 / harp_*.mp3   the instrument notes, copied from the castle repo;  df_wind.mp3, df_chime.mp3, and the raid's one-shot sounds (df_crack, df_shatter, df_freeze, df_go, df_pop, df_whiteout, df_win)

In Otherside: place ice_castle.html (only a small ice crystal appears), connect icecastle_remote.html with PIN 4237, press LIVE BUILD.
