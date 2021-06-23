# Sound Effects
Sound ID | Description | Relative to | FMOD Event Name | Done
--- | --- | --- | --- | ---
**player_step_grass** | Sound for player stepping on grass surface  | Player Character | `event:/Player/Grass/Running_on_Grass` | :heavy_check_mark:
**player_step_stone** | Sound for player stepping on stone surface (ex.: stone path) | Player Character | `event:/Player/Stone/walk_on_stone` | :heavy_check_mark:
**player_step_wood** | Sound for player stepping on wood surface | Player Character | `event:/Player/Wood/wood` | :heavy_check_mark:
**player_step_water** | Sound for player stepping on water | Player Character | `event:/Player/Water/water_step` | :heavy_check_mark:
**player_idle** | Sound for player idle state | Player Character | | :white_check_mark:
**player_jump** | Sound for player jump | Player Character | `event:/Player/Jump/jum off grass` | :heavy_check_mark:
**player_land** | Sound for player landing | Player Character | `event:/Player/Grass/Landing_on_Grass` | :heavy_check_mark:
**player_climb** | Sound for player climb | Player Character | `event:/Player/climb` | :heavy_check_mark:
**player_melee_attack** | Sound for player melee attack | Player Character | `event:/Player/Attacks/highkick_miss` | :heavy_check_mark:
**player_high_kick_hit** | Sound for player high kick attack hit | Player Character | `event:/Player/Attacks/highkick_impact` | :heavy_check_mark:
**player_punch_hit** | Sound for player punch attack hit | Player Character | `event:/Player/Attacks/punch` | :heavy_check_mark:
**player_sword_swing** | Sound for player swinging sword | Player Character | `event:/Player/Sword/Sword Swing` | :heavy_check_mark:
**player_sword_basic** | Sound for player basic sword attack (1 slash) | Player Character | `event:/Player/Sword/Stab` | :heavy_check_mark:
**player_sword_heavy** | Sound for player heavy attack (last attack in combo) | Player Character | `event:/Player/Sword/Heavy Attack` | :heavy_check_mark:
**player_fire_breath** | Sound for player fire breath ability | Player Character | `event:/Player/Attacks/fire_breath` | :heavy_check_mark:
**player_fire_wall** | Sound for player fire wall ability | Player Character | `event:/Player/Attacks/fire_wall` | :heavy_check_mark:
**player_leap_start** | Sound for player initiating leap | Player Character | `event:/Player/Jump/fire_jump` | :heavy_check_mark:
**player_leap_end** | Sound for player ending leap | Player Character | `event:/Player/Jump/fall fire` | :heavy_check_mark:
**player_dodge** | Sound for player dodge roll (dash) | Player Character | `event:/Player/Dodge_roll` | :heavy_check_mark:
**player_wield** | Sound for player wielding the sword | Player Character | `event:/Player/Sword/Sword Take out 2` | :heavy_check_mark:
**player_unwield** | Sound for player unwielding the sword | Player Character | `event:/Player/Sword/Take Sword Out` | :heavy_check_mark:
**player_struggle** | Misc. sounds for player struggle | Player Character | | :white_check_mark:
**player_fall** | Sound for player fall death (falls of the map into the void) | Player Character | | :white_check_mark:
**player_death** | Sound for player death (drop) | Player Character | `event:/Player/Death/drop dead fast` | :heavy_check_mark:
**player_pick_up** | Sound for player picking up object | Player Character | `event:/Player/pick_up` | :heavy_check_mark:
**fire_demon_step** | Sound for Fire Demon step | Fire Demon Character | | :white_check_mark:
**fire_demon_attack** | Sound for Fire Demon attack (throws fireball) | Fire Demon Character | `event:/Enemy/idle demon ` | :heavy_check_mark:
**fire_demon_attack_hit** | Sound for Fire Demon attack hit (fireball hit surface/player) | Fire Demon Character | `event:/Enemy/fire ball` | :heavy_check_mark:
**fire_demon_pre_death** | Sound for Fire Demon death (fall on knees) | Fire Demon Character | `event:/Player/Death/drop dead heavy` | :heavy_check_mark:
**fire_demon_death** | Sound for Fire Demon death (drop) | Fire Demon Character | `event:/Player/Death/drop dead fast` | :heavy_check_mark:
**purple_demon_fly** | Sound for Purple Demon fly (wings) | Purple Demon Character | `event:/Player/Jump/wing_flap` | :heavy_check_mark:
**purple_demon_attack** | Sound for Purple Demon attack | Purple Demon Character | | :white_check_mark:
**purple_demon_death** | Sound for Purple Demon death | Purple Demon Character | | :white_check_mark:
**great_demon_step** | Sound for Great Demon walking | Great Demon Character | `event:/Enemy/Giant/giant_walk` | :heavy_check_mark:
**great_demon_taunt** | Sound for Great Demon taunt | Great Demon Character | `event:/Enemy/Giant/giant_noise` | :heavy_check_mark:
**great_demon_stomp** | Sound for Great Demon stomping | Great Demon Character | `event:/Enemy/Giant/stump` | :heavy_check_mark:
**great_demon_attack_swing** | Sound for Great Demon attack swing | Great Demon Character | `event:/Enemy/Giant/swing_giant` | :heavy_check_mark:
**great_demon_attack_hit** | Sound for Great Demon attack hit | Great Demon Character | `event:/Enemy/Giant/giant_hit_` | :heavy_check_mark:
**great_demon_pre_death** | Sound for Great Demon death (fall on knees) | Great Demon Character | `event:/Player/Death/drop dead heavy` | :heavy_check_mark:
**great_demon_death** | Sound for Great Demon death (drop) | Great Demon Character | `event:/Player/Death/drop dead fast` | :heavy_check_mark:
**chest_opening** | Sound of chest opening | Chest | `event:/Chest/chest-opening` | :heavy_check_mark:
**chest_closing** | Sound of chest closing | Chest | `event:/Chest/chest-close` | :heavy_check_mark:
**zipline_start** | Sound of starting to use zipline | Zipline | `event:/Zipline/zipline_start` | :heavy_check_mark:
**zipline_end** | Sound of finishing using zipline | Zipline | `event:/Zipline/zipline_end` | :heavy_check_mark:
**env_river** | Enviroment sound of a river running | Environment (Level 1 - Village) | `event:/River/river` | :heavy_check_mark:
**env_waterfall** | Enviroment sound of a waterfall | Environment (Level 1 - Village) | `event:/Ambiance/waterfall` | :heavy_check_mark:
**env_wind** | Enviroment sound of wind | Environment (Level 1 - Village) | | :white_check_mark:
**env_volcano** | Enviroment sound of a volcano eruption | Environment (Level 2 - Hell) | | :white_check_mark:
**env_lava** | Enviroment sound of lava | Environment (Level 2 - Hell) | | :white_check_mark:
**menu_item_click** | Sound for item click on menus | UI | `event:/Click` | :heavy_check_mark:

# Music
Music ID | Description | Relative to | FMOD Event Name | Done
--- | --- | --- | --- | ---
**village_st** | Music for non-combat situations in the Village level | Environment (Level 1 - Village) | `event:/Ambiance/Peacefull_AMB_sound` | :heavy_check_mark: **NOT USED**
**hell_st** | Music for non-combat situations in the Hell level | Environment (Level 2 - Hell) | | :white_check_mark:
**combat_st** | Music for combat situations | Environment | `event:/Ambiance/musica geral` | :heavy_check_mark: