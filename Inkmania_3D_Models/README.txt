INKMANIA - 3D CHARACTER MODELS
==============================

44 models exported straight from the game's own 3D characters (the same shapes,
colours and outfits you see in Inkmania), saved as .glb (glTF 2.0 binary).
Every file was checked with the official Khronos glTF Validator: 0 errors, 0 warnings.

WHAT IS INSIDE
  Heroes/Ink              10 files - Ink in all 10 outfits
  Heroes/Inaya            10 files - Inaya in all 10 outfits
  Story_Characters         6 files - Mr. Cloud, Mr. Cloud (storm), Cloud (friend),
                                     The Critic, The Critic (ally, purple), Danish the Writer
  Bosses/Chapter3_BookOne  3 files - The Fade, The Eraser, The Blank
  Bosses/Chapter4_TheWriter 5 files - The Deadline, The Typo, The Spill, The Rejection, Doubt
  Bosses/Chapter5-6_InsideTheMind 10 files - Scatterbrain, Worry, Regret, Anger, Fear,
                                     Distraction, Comparison, Burnout, Later, The Shadow Writer
  Previews/               a picture of every model
  Overview.png            all 44 models on one sheet

HOW TO OPEN
  - Windows: double-click a .glb (opens in "3D Viewer"), or drag it into
    https://gltf-viewer.donmccurdy.com in any browser.
  - Blender: File > Import > glTF 2.0 (.glb/.gltf).
  - Unity: add the "glTFast" package (Package Manager > Add package by name:
    com.unity.cloud.gltfast), then drag the .glb into the Assets folder.
  - Unreal: Edit > Plugins > enable "glTF Importer", then Import.
  - Three.js / web: GLTFLoader.

GOOD TO KNOW
  - Each model stands on the ground (feet at Y = 0), is centred, and faces the
    front (+Z). Units are game units (Ink is about 1.6 tall).
  - The models are in a neutral pose. In the game they are animated by code
    (bounce, blink, mouth, arms), so the files have no skeleton or animation.
    For animation in Blender/Unity, add a rig (for example with Mixamo or
    Blender's Rigify) or animate the separate parts (eyes, arms, hats are
    separate pieces).
  - Materials are glossy PBR (metal/roughness); eyes and small details use
    unlit colours, exactly like the game's "Realistic" style.
  - The black cartoon outline is a game shader effect, so it is not part of the
    files. In Blender you can add it back with a Solidify modifier (flip normals,
    black material) or with Freestyle.
  - Mama Ink, the Black Lines and the crumpled-page friends are drawn in 2D in
    the game, so they have no 3D model yet.

SIZES (width x height x depth, triangles, file size)
  Heroes/Ink/Ink_01_Classic.glb                                   1.13 x  1.62 x   1.2    6,230 tris      201 KB
  Heroes/Ink/Ink_02_SuperInk.glb                                  1.13 x  1.62 x   1.2    6,276 tris      195 KB
  Heroes/Ink/Ink_03_CoolCap.glb                                   1.13 x  1.62 x   1.2    7,796 tris      262 KB
  Heroes/Ink/Ink_04_Wizard.glb                                    1.13 x  1.81 x   1.2    6,914 tris      228 KB
  Heroes/Ink/Ink_05_RoyalInk.glb                                  1.13 x  1.62 x   1.2    8,992 tris      304 KB
  Heroes/Ink/Ink_06_Astronaut.glb                                 1.13 x  1.64 x   1.2    8,732 tris      280 KB
  Heroes/Ink/Ink_07_Ninja.glb                                     1.13 x  1.62 x  1.02    6,286 tris      207 KB
  Heroes/Ink/Ink_08_GoldenHero.glb                                 1.5 x  1.62 x   1.3   10,976 tris      371 KB
  Heroes/Ink/Ink_09_Pirate.glb                                    1.13 x  1.62 x   1.2    7,776 tris      252 KB
  Heroes/Ink/Ink_10_Knight.glb                                    1.13 x  1.67 x  1.07    8,230 tris      255 KB
  Heroes/Inaya/Inaya_01_Classic.glb                                1.3 x  1.62 x   1.3   12,598 tris      427 KB
  Heroes/Inaya/Inaya_02_FlowerGirl.glb                             1.3 x  1.62 x   1.3   32,310 tris      981 KB
  Heroes/Inaya/Inaya_03_Princess.glb                               1.3 x  1.62 x   1.3   12,992 tris      437 KB
  Heroes/Inaya/Inaya_04_Sporty.glb                                 1.3 x  1.62 x   1.3   14,164 tris      488 KB
  Heroes/Inaya/Inaya_05_Fairy.glb                                 1.34 x  1.62 x   1.3   32,288 tris      977 KB
  Heroes/Inaya/Inaya_06_LittleWitch.glb                            1.3 x  1.81 x   1.3   13,262 tris      453 KB
  Heroes/Inaya/Inaya_07_SpaceGirl.glb                              1.3 x  1.64 x   1.3   15,080 tris      505 KB
  Heroes/Inaya/Inaya_08_Superstar.glb                              1.5 x  1.62 x  1.43   17,324 tris      596 KB
  Heroes/Inaya/Inaya_09_Unicorn.glb                                1.3 x  1.62 x   1.3   13,050 tris      442 KB
  Heroes/Inaya/Inaya_10_SuperGirl.glb                              1.3 x  1.62 x   1.3   13,288 tris      440 KB
  Story_Characters/MrCloud.glb                                    3.76 x  2.64 x  2.07    8,440 tris      265 KB
  Story_Characters/MrCloud_Storm.glb                              3.76 x  2.64 x  2.07    8,440 tris      266 KB
  Story_Characters/Cloud_Friend.glb                                1.8 x  1.28 x  1.11    2,848 tris       92 KB
  Story_Characters/TheCritic.glb                                  1.74 x  3.85 x  1.05    3,788 tris      161 KB
  Story_Characters/TheCritic_Ally.glb                             1.74 x  3.85 x  1.05    3,788 tris      161 KB
  Story_Characters/Danish_TheWriter.glb                           4.16 x  4.25 x  4.07    9,984 tris      362 KB
  Bosses/Chapter3_BookOne/TheFade.glb                             2.59 x  2.75 x  2.58    2,080 tris       87 KB
  Bosses/Chapter3_BookOne/TheEraser.glb                           2.25 x  1.24 x  1.16    1,856 tris       71 KB
  Bosses/Chapter3_BookOne/TheBlank.glb                            2.59 x  2.75 x  2.58    2,080 tris       87 KB
  Bosses/Chapter4_TheWriter/TheDeadline.glb                       2.52 x  2.95 x  0.85    4,368 tris      163 KB
  Bosses/Chapter4_TheWriter/TheTypo.glb                           3.88 x  2.35 x  2.28    2,920 tris      189 KB
  Bosses/Chapter4_TheWriter/TheSpill.glb                          2.68 x   1.9 x  2.05    3,416 tris      132 KB
  Bosses/Chapter4_TheWriter/TheRejection.glb                       2.5 x  1.62 x  0.32    1,907 tris       77 KB
  Bosses/Chapter4_TheWriter/Doubt.glb                              2.7 x  3.48 x  1.66    5,788 tris      179 KB
  Bosses/Chapter5-6_InsideTheMind/TheScatterbrain.glb             3.34 x  3.04 x  3.42    7,210 tris      228 KB
  Bosses/Chapter5-6_InsideTheMind/Worry.glb                       2.84 x  3.53 x  2.97    8,536 tris      267 KB
  Bosses/Chapter5-6_InsideTheMind/Regret.glb                       2.1 x  2.65 x  0.29    1,846 tris      278 KB
  Bosses/Chapter5-6_InsideTheMind/Anger.glb                        2.3 x   1.9 x   2.3    3,988 tris      156 KB
  Bosses/Chapter5-6_InsideTheMind/Fear.glb                         2.6 x  2.64 x  2.63    8,440 tris      288 KB
  Bosses/Chapter5-6_InsideTheMind/Distraction.glb                  1.5 x   2.5 x  0.36    2,558 tris      163 KB
  Bosses/Chapter5-6_InsideTheMind/Comparison.glb                  2.34 x  3.34 x  0.32    4,070 tris      161 KB
  Bosses/Chapter5-6_InsideTheMind/Burnout.glb                     4.55 x  1.45 x  1.34    3,472 tris      136 KB
  Bosses/Chapter5-6_InsideTheMind/Later.glb                       2.96 x  2.83 x  1.57    4,934 tris      156 KB
  Bosses/Chapter5-6_InsideTheMind/TheShadowWriter.glb             4.41 x  2.64 x  2.42   14,834 tris      604 KB

Total: 44 models, 12.7 MB.
