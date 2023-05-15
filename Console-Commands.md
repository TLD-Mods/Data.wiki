*   [1 Usage](#Usage)
*   [2 Commands](#Commands)
*   [3 CONDITION](#CONDITION)
    *   [3.1 set\_condition](#set_condition)
    *   [3.2 set\_cold](#set_cold)
    *   [3.3 set\_fatigue](#set_fatigue)
    *   [3.4 set\_thirst](#set_thirst)
    *   [3.5 set\_hunger](#set_hunger)
    *   [3.6 get\_condition](#get_condition)
    *   [3.7 get\_cold](#get_cold)
    *   [3.8 get\_fatigue](#get_fatigue)
    *   [3.9 get\_thirst](#get_thirst)
    *   [3.10 get\_hunger](#get_hunger)
*   [4 TIME](#TIME)
    *   [4.1 set\_time](#set_time)
    *   [4.2 timescale](#timescale)
    *   [4.3 pass\_time](#pass_time)
    *   [4.4 timeaccelarate](#timeaccelarate)
*   [5 WEATHER](#WEATHER)
    *   [5.1 set\_weather](#set_weather)
    *   [5.2 lock\_weather](#lock_weather)
    *   [5.3 lock\_weather\_instant](#lock_weather_instant)
    *   [5.4 next\_weather](#next_weather)
    *   [5.5 next\_weatherset](#next_weatherset)
    *   [5.6 random\_weather](#random_weather)
    *   [5.7 debug\_weather](#debug_weather)
    *   [5.8 set\_wind](#set_wind)
    *   [5.9 set\_wind\_immediate](#set_wind_immediate)
    *   [5.10 lock\_wind](#lock_wind)
    *   [5.11 lock\_temperature](#lock_temperature)
    *   [5.12 fog\_scale](#fog_scale)
    *   [5.13 aurora](#aurora)
    *   [5.14 force\_aurora](#force_aurora)
    *   [5.15 force\_aurora\_duration](#force_aurora_duration)
    *   [5.16 force\_aurora\_immediate](#force_aurora_immediate)
    *   [5.17 enable\_aurorafields](#enable_aurorafields)
    *   [5.18 set\_aurora\_cine\_colours](#set_aurora_cine_colours)
*   [6 SKILL](#SKILL)
    *   [6.1 skill\_archery](#skill_archery)
    *   [6.2 skill\_archery\_level](#skill_archery_level)
    *   [6.3 skill\_carcassharvesting](#skill_carcassharvesting)
    *   [6.4 skill\_carcassharvesting\_level](#skill_carcassharvesting_level)
    *   [6.5 skill\_clothingrepair](#skill_clothingrepair)
    *   [6.6 skill\_clothingrepair\_level](#skill_clothingrepair_level)
    *   [6.7 skill\_cooking](#skill_cooking)
    *   [6.8 skill\_cooking\_level](#skill_cooking_level)
    *   [6.9 skill\_firestarting](#skill_firestarting)
    *   [6.10 skill\_firestarting\_level](#skill_firestarting_level)
    *   [6.11 skill\_gunsmithing](#skill_gunsmithing)
    *   [6.12 skill\_gunsmithing\_level](#skill_gunsmithing_level)
    *   [6.13 skill\_icefishing](#skill_icefishing)
    *   [6.14 skill\_icefishing\_level](#skill_icefishing_level)
    *   [6.15 skill\_revolver](#skill_revolver)
    *   [6.16 skill\_revolver\_level](#skill_revolver_level)
    *   [6.17 skill\_rifle](#skill_rifle)
    *   [6.18 skill\_rifle\_level](#skill_rifle_level)
    *   [6.19 skill\_toolrepair](#skill_toolrepair)
    *   [6.20 skill\_toolrepair\_level](#skill_toolrepair_level)
*   [7 GEARS](#GEARS)
    *   [7.1 add](#add)
    *   [7.2 add\_all\_gear](#add_all_gear)
    *   [7.3 add\_type](#add_type)
    *   [7.4 gear\_add](#gear_add)
    *   [7.5 gear\_add\_type](#gear_add_type)
    *   [7.6 bow](#bow)
    *   [7.7 flaregun](#flaregun)
    *   [7.8 revolver](#revolver)
    *   [7.9 rifle](#rifle)
*   [8 HEALTH](#HEALTH)
    *   [8.1 afflictions](#afflictions)
    *   [8.2 afflictions\_cure](#afflictions_cure)
    *   [8.3 afflictions\_nofx](#afflictions_nofx)
    *   [8.4 blood\_loss](#blood_loss)
    *   [8.5 blood\_loss\_cure](#blood_loss_cure)
    *   [8.6 blood\_loss\_no\_damage](#blood_loss_no_damage)
    *   [8.7 blood\_loss\_nofx](#blood_loss_nofx)
    *   [8.8 brokenrib](#brokenrib)
    *   [8.9 brokenrib\_cure](#brokenrib_cure)
    *   [8.10 brokenrib\_minor](#brokenrib_minor)
    *   [8.11 burns](#burns)
    *   [8.12 burns\_cure](#burns_cure)
    *   [8.13 burns\_electric](#burns_electric)
    *   [8.14 burns\_electric\_cure](#burns_electric_cure)
    *   [8.15 burns\_electric\_nofx](#burns_electric_nofx)
    *   [8.16 burns\_nofx](#burns_nofx)
    *   [8.17 cabinfever](#cabinfever)
    *   [8.18 cabinfever\_cure](#cabinfever_cure)
    *   [8.19 cabinfever\_nofx](#cabinfever_nofx)
    *   [8.20 dysentery](#dysentery)
    *   [8.21 dysentery\_cure](#dysentery_cure)
    *   [8.22 dysentery\_nofx](#dysentery_nofx)
    *   [8.23 food\_poison](#food_poison)
    *   [8.24 food\_poison\_cure](#food_poison_cure)
    *   [8.25 food\_poison\_nofx](#food_poison_nofx)
    *   [8.26 frostbite](#frostbite)
    *   [8.27 frostbite\_cure](#frostbite_cure)
    *   [8.28 frostbite\_nofx](#frostbite_nofx)
    *   [8.29 hypothermia\_cure](#hypothermia_cure)
    *   [8.30 hypothermia\_nofx](#hypothermia_nofx)
    *   [8.31 infection](#infection)
    *   [8.32 infection\_cure](#infection_cure)
    *   [8.33 infection\_nofx](#infection_nofx)
    *   [8.34 infection\_risk](#infection_risk)
    *   [8.35 infection\_risk\_constant](#infection_risk_constant)
    *   [8.36 infection\_risk\_cure](#infection_risk_cure)
    *   [8.37 infection\_risk\_nofx](#infection_risk_nofx)
    *   [8.38 parasites](#parasites)
    *   [8.39 parasites\_cure](#parasites_cure)
    *   [8.40 parasites\_nofx](#parasites_nofx)
    *   [8.41 parasites\_risk](#parasites_risk)
    *   [8.42 parasites\_risk\_nofx](#parasites_risk_nofx)
    *   [8.43 sprain\_ankle](#sprain_ankle)
    *   [8.44 sprain\_ankle\_cure](#sprain_ankle_cure)
    *   [8.45 sprain\_ankle\_nofx](#sprain_ankle_nofx)
    *   [8.46 sprain\_ankle\_nofx\_unique](#sprain_ankle_nofx_unique)
    *   [8.47 sprain\_wrist](#sprain_wrist)
    *   [8.48 sprain\_wrist\_cure](#sprain_wrist_cure)
    *   [8.49 sprain\_wrist\_nofx](#sprain_wrist_nofx)
    *   [8.50 buffs\_add\_all](#buffs_add_all)
    *   [8.51 buffs\_lose\_all](#buffs_lose_all)
    *   [8.52 well\_fed](#well_fed)
*   [9 DATA](#DATA)
    *   [9.1 autosave](#autosave)
    *   [9.2 save](#save)
    *   [9.3 save\_view](#save_view)
    *   [9.4 enable\_saveload](#enable_saveload)
    *   [9.5 episode\_complete](#episode_complete)
    *   [9.6 episode\_continue](#episode_continue)
    *   [9.7 episode\_unlock](#episode_unlock)
    *   [9.8 feat\_blizzardwalker](#feat_blizzardwalker)
    *   [9.9 feat\_booksmarts](#feat_booksmarts)
    *   [9.10 feat\_coldfusion](#feat_coldfusion)
    *   [9.11 feat\_efficientmachine](#feat_efficientmachine)
    *   [9.12 feat\_experttrapper](#feat_experttrapper)
    *   [9.13 feat\_firemaster](#feat_firemaster)
    *   [9.14 feat\_freerunner](#feat_freerunner)
    *   [9.15 feat\_set\_enabled](#feat_set_enabled)
    *   [9.16 feat\_snowwalker](#feat_snowwalker)
    *   [9.17 feat\_straighttoheart](#feat_straighttoheart)
    *   [9.18 feat\_unlock\_all](#feat_unlock_all)
    *   [9.19 achievement\_unlock](#achievement_unlock)
    *   [9.20 reset\_steam\_achievements](#reset_steam_achievements)
*   [10 SYSTEM](#SYSTEM)
    *   [10.1 decayscale](#decayscale)
    *   [10.2 fly](#fly)
    *   [10.3 unlimited\_sprint](#unlimited_sprint)
    *   [10.4 force\_gear\_weight](#force_gear_weight)
    *   [10.5 reset\_forced\_gear\_weight](#reset_forced_gear_weight)
    *   [10.6 ghost](#ghost)
    *   [10.7 enableghost](#enableghost)
    *   [10.8 god](#god)
    *   [10.9 map\_enablegps](#map_enablegps)
    *   [10.10 map\_reveal](#map_reveal)
    *   [10.11 map\_screenshot](#map_screenshot)
    *   [10.12 map\_unlock\_region](#map_unlock_region)
    *   [10.13 mapmarker\_add](#mapmarker_add)
    *   [10.14 mapmarker\_remove](#mapmarker_remove)
    *   [10.15 pos](#pos)
    *   [10.16 warp](#warp)
    *   [10.17 tp](#tp)
    *   [10.18 scene](#scene)
    *   [10.19 scene\_list](#scene_list)
    *   [10.20 scene\_name](#scene_name)
    *   [10.21 search](#search)
    *   [10.22 quit](#quit)
    *   [10.23 clear](#clear)
*   [11 SPAWN](#SPAWN)
    *   [11.1 spawn\_aurorabear](#spawn_aurorabear)
    *   [11.2 spawn\_aurorawolf](#spawn_aurorawolf)
    *   [11.3 spawn\_bear](#spawn_bear)
    *   [11.4 spawn\_bear\_challenge](#spawn_bear_challenge)
    *   [11.5 spawn\_bear\_old](#spawn_bear_old)
    *   [11.6 spawn\_grey\_wolf](#spawn_grey_wolf)
    *   [11.7 spawn\_grey\_wolf\_aurora](#spawn_grey_wolf_aurora)
    *   [11.8 spawn\_moose](#spawn_moose)
    *   [11.9 spawn\_rabbit](#spawn_rabbit)
    *   [11.10 spawn\_stag](#spawn_stag)
    *   [11.11 spawn\_wolf](#spawn_wolf)
*   [12 FORCE](#FORCE)
    *   [12.1 force\_crouch](#force_crouch)
    *   [12.2 force\_fire\_starting\_success](#force_fire_starting_success)
    *   [12.3 force\_gc](#force_gc)
    *   [12.4 force\_gc\_verbose](#force_gc_verbose)
    *   [12.5 force\_howl](#force_howl)
    *   [12.6 force\_jam](#force_jam)
    *   [12.7 force\_no\_jam](#force_no_jam)
    *   [12.8 force\_limp](#force_limp)
    *   [12.9 force\_limp\_slow](#force_limp_slow)
    *   [12.10 force\_mobility\_reduction](#force_mobility_reduction)
    *   [12.11 force\_no\_random\_sprain](#force_no_random_sprain)
    *   [12.12 force\_no\_sprainwrist](#force_no_sprainwrist)
    *   [12.13 force\_skip\_enabled](#force_skip_enabled)
    *   [12.14 force\_sleep\_length](#force_sleep_length)
    *   [12.15 force\_walk](#force_walk)
*   [13 DEBUG](#DEBUG)
    *   [13.1 debug\_ai](#debug_ai)
    *   [13.2 debug\_ai\_closestonly](#debug_ai_closestonly)
    *   [13.3 debug\_ai\_lite](#debug_ai_lite)
    *   [13.4 debug\_ai\_spawn](#debug_ai_spawn)
    *   [13.5 debug\_ai\_states](#debug_ai_states)
    *   [13.6 debug\_allowed\_to\_save\_verbose](#debug_allowed_to_save_verbose)
    *   [13.7 debug\_asset\_bundles](#debug_asset_bundles)
    *   [13.8 debug\_bearhuntredux](#debug_bearhuntredux)
    *   [13.9 debug\_camera](#debug_camera)
    *   [13.10 debug\_clothing](#debug_clothing)
    *   [13.11 debug\_damage](#debug_damage)
    *   [13.12 debug\_dialogue](#debug_dialogue)
    *   [13.13 debug\_heavy\_breathing](#debug_heavy_breathing)
    *   [13.14 debug\_keyboard\_shortcuts](#debug_keyboard_shortcuts)
    *   [13.15 debug\_mission](#debug_mission)
    *   [13.16 debug\_navmesh](#debug_navmesh)
    *   [13.17 debug\_npc](#debug_npc)
    *   [13.18 debug\_phone](#debug_phone)
    *   [13.19 debug\_player](#debug_player)
    *   [13.20 debug\_position](#debug_position)
    *   [13.21 debug\_projectile](#debug_projectile)
    *   [13.22 debug\_radialspawning](#debug_radialspawning)
    *   [13.23 debug\_story\_hud](#debug_story_hud)
    *   [13.24 debug\_struggle](#debug_struggle)
    *   [13.25 debug\_text\_hide](#debug_text_hide)
    *   [13.26 debug\_text\_show](#debug_text_show)
    *   [13.27 debug\_timer](#debug_timer)
    *   [13.28 debug\_view\_mode](#debug_view_mode)
    *   [13.29 debug\_voice\_ui](#debug_voice_ui)
    *   [13.30 debug\_voice\_verbose](#debug_voice_verbose)
    *   [13.31 debug\_wolfhowl](#debug_wolfhowl)
*   [14 OTHER COMMANDS](#OTHER_COMMANDS)
    *   [14.1 ai\_batchgroundraycast](#ai_batchgroundraycast)
    *   [14.2 ai\_continuouscollision](#ai_continuouscollision)
    *   [14.3 ai\_feeding\_test](#ai_feeding_test)
    *   [14.4 almanac\_debug](#almanac_debug)
    *   [14.5 atlas\_sd](#atlas_sd)
    *   [14.6 audiospline\_usejobsystem](#audiospline_usejobsystem)
    *   [14.7 bear\_hunt\_redux](#bear_hunt_redux)
    *   [14.8 bearhuntredux\_encounter\_activate](#bearhuntredux_encounter_activate)
    *   [14.9 bearhuntredux\_encounter\_last](#bearhuntredux_encounter_last)
    *   [14.10 bearhuntredux\_encounter\_poststrugglemode](#bearhuntredux_encounter_poststrugglemode)
    *   [14.11 bearspear](#bearspear)
    *   [14.12 blueprint\_unlock](#blueprint_unlock)
    *   [14.13 breakdown\_all](#breakdown_all)
    *   [14.14 capture](#capture)
    *   [14.15 capture\_anim](#capture_anim)
    *   [14.16 capture\_farclip](#capture_farclip)
    *   [14.17 capture\_framerate](#capture_framerate)
    *   [14.18 capture\_lighting](#capture_lighting)
    *   [14.19 capture\_lighting\_all](#capture_lighting_all)
    *   [14.20 capture\_mode](#capture_mode)
    *   [14.21 capture\_toggle](#capture_toggle)
    *   [14.22 challenge\_complete](#challenge_complete)
    *   [14.23 challenge\_complete\_all](#challenge_complete_all)
    *   [14.24 character\_splitstep\_optimization](#character_splitstep_optimization)
    *   [14.25 cinematic\_fade\_blackout](#cinematic_fade_blackout)
    *   [14.26 clear\_force\_sleep\_length](#clear_force_sleep_length)
    *   [14.27 close\_ui](#close_ui)
    *   [14.28 container\_test](#container_test)
    *   [14.29 create\_jump](#create_jump)
    *   [14.30 crow\_flyover\_test](#crow_flyover_test)
    *   [14.31 damage\_multiplier](#damage_multiplier)
    *   [14.32 deferred\_rendering](#deferred_rendering)
    *   [14.33 dialogue\_assign](#dialogue_assign)
    *   [14.34 dialogue\_logchoices](#dialogue_logchoices)
    *   [14.35 dialogue\_setanimationparameter](#dialogue_setanimationparameter)
    *   [14.36 dialogue\_setanimationstate](#dialogue_setanimationstate)
    *   [14.37 dialogue\_setframing](#dialogue_setframing)
    *   [14.38 disable\_ai](#disable_ai)
    *   [14.39 disable\_aim\_breathing](#disable_aim_breathing)
    *   [14.40 disable\_aim\_depth\_of\_field](#disable_aim_depth_of_field)
    *   [14.41 disable\_aim\_shake](#disable_aim_shake)
    *   [14.42 disable\_aim\_stamina](#disable_aim_stamina)
    *   [14.43 disable\_aim\_sway](#disable_aim_sway)
    *   [14.44 disable\_ambient\_sway](#disable_ambient_sway)
    *   [14.45 disable\_invalid\_ai](#disable_invalid_ai)
    *   [14.46 drop\_lit\_item\_in\_hands](#drop_lit_item_in_hands)
    *   [14.47 drop\_scatter\_item\_in\_hands](#drop_scatter_item_in_hands)
    *   [14.48 dump\_mission\_objects](#dump_mission_objects)
    *   [14.49 dump\_weapon\_ids](#dump_weapon_ids)
    *   [14.50 exception\_test](#exception_test)
    *   [14.51 fade\_in](#fade_in)
    *   [14.52 fade\_out](#fade_out)
    *   [14.53 fade\_out\_immediate](#fade_out_immediate)
    *   [14.54 fancy](#fancy)
    *   [14.55 farclip](#farclip)
    *   [14.56 fatigue\_locked](#fatigue_locked)
    *   [14.57 forward\_rendering](#forward_rendering)
    *   [14.58 fphands](#fphands)
    *   [14.59 fphands\_mesh](#fphands_mesh)
    *   [14.60 framerate\_cap](#framerate_cap)
    *   [14.61 get\_game\_state](#get_game_state)
    *   [14.62 graphics\_version](#graphics_version)
    *   [14.63 help: usage: help \[command\]](#help:_usage:_help_%5Bcommand%5D)
    *   [14.64 hide\_testbuild\_watermark](#hide_testbuild_watermark)
    *   [14.65 hunted2\_endgame](#hunted2_endgame)
    *   [14.66 hypothermia](#hypothermia)
    *   [14.67 invulnerable](#invulnerable)
    *   [14.68 is\_mission\_active](#is_mission_active)
    *   [14.69 knowledge\_dump](#knowledge_dump)
    *   [14.70 knowledge\_unlock](#knowledge_unlock)
    *   [14.71 lamp\_infinite](#lamp_infinite)
    *   [14.72 lang](#lang)
    *   [14.73 leanto](#leanto)
    *   [14.74 lighting\_preview](#lighting_preview)
    *   [14.75 list\_unexplored\_interiors](#list_unexplored_interiors)
    *   [14.76 loadfadeout](#loadfadeout)
    *   [14.77 loadpriority](#loadpriority)
    *   [14.78 lock\_player](#lock_player)
    *   [14.79 lod\_bias](#lod_bias)
    *   [14.80 log\_all\_faithful\_cartographer](#log_all_faithful_cartographer)
    *   [14.81 log\_faithful\_cartographer](#log_faithful_cartographer)
    *   [14.82 makestrugglepartnerflee](#makestrugglepartnerflee)
    *   [14.83 menublur](#menublur)
    *   [14.84 mission\_add](#mission_add)
    *   [14.85 mission\_add\_filter\_tags](#mission_add_filter_tags)
    *   [14.86 mission\_jump](#mission_jump)
    *   [14.87 mission\_remove](#mission_remove)
    *   [14.88 mission\_remove\_filter\_tags](#mission_remove_filter_tags)
    *   [14.89 mj](#mj)
    *   [14.90 neverdie](#neverdie)
    *   [14.91 npc\_bloodloss](#npc_bloodloss)
    *   [14.92 npc\_conditionupdate](#npc_conditionupdate)
    *   [14.93 npc\_disable\_conditions](#npc_disable_conditions)
    *   [14.94 npc\_goto](#npc_goto)
    *   [14.95 npc\_goto\_marker](#npc_goto_marker)
    *   [14.96 npc\_invulnerable](#npc_invulnerable)
    *   [14.97 outdoorsceneroot\_cache](#outdoorsceneroot_cache)
    *   [14.98 phone\_startringing](#phone_startringing)
    *   [14.99 phone\_stopringing](#phone_stopringing)
    *   [14.100 physics\_autosync](#physics_autosync)
    *   [14.101 play\_dd](#play_dd)
    *   [14.102 play\_exploremusic](#play_exploremusic)
    *   [14.103 play\_fp\_cinematic](#play_fp_cinematic)
    *   [14.104 play\_movie](#play_movie)
    *   [14.105 play\_movie\_alpha](#play_movie_alpha)
    *   [14.106 play\_movie\_alpha\_ext](#play_movie_alpha_ext)
    *   [14.107 play\_sorrowmusic](#play_sorrowmusic)
    *   [14.108 play\_sound](#play_sound)
    *   [14.109 play\_soundlogduration](#play_soundlogduration)
    *   [14.110 play\_timeline](#play_timeline)
    *   [14.111 play\_unistorm\_anim](#play_unistorm_anim)
    *   [14.112 play\_voice](#play_voice)
    *   [14.113 player\_stunned](#player_stunned)
    *   [14.114 popup](#popup)
    *   [14.115 postprocess\_globaloptim](#postprocess_globaloptim)
    *   [14.116 pulse\_electrocution](#pulse_electrocution)
    *   [14.117 pulse\_pain](#pulse_pain)
    *   [14.118 pulse\_stim](#pulse_stim)
    *   [14.119 random\_voice](#random_voice)
    *   [14.120 record\_fps](#record_fps)
    *   [14.121 rejump](#rejump)
    *   [14.122 restore\_view](#restore_view)
    *   [14.123 rumble](#rumble)
    *   [14.124 safezone](#safezone)
    *   [14.125 sandbox](#sandbox)
    *   [14.126 set\_blur\_level](#set_blur_level)
    *   [14.127 set\_cinematicproperty](#set_cinematicproperty)
    *   [14.128 set\_elapsed\_hours](#set_elapsed_hours)
    *   [14.129 set\_fixeddeltatime](#set_fixeddeltatime)
    *   [14.130 set\_hours\_played](#set_hours_played)
    *   [14.131 set\_image\_filter](#set_image_filter)
    *   [14.132 set\_jump\_creation](#set_jump_creation)
    *   [14.133 set\_min\_airtemp](#set_min_airtemp)
    *   [14.134 set\_quality](#set_quality)
    *   [14.135 set\_slowdown\_hold](#set_slowdown_hold)
    *   [14.136 set\_spawn](#set_spawn)
    *   [14.137 shader\_toggle](#shader_toggle)
    *   [14.138 shadow\_cascades](#shadow_cascades)
    *   [14.139 shake\_camera](#shake_camera)
    *   [14.140 show\_calories](#show_calories)
    *   [14.141 show\_coords](#show_coords)
    *   [14.142 show\_days\_survived](#show_days_survived)
    *   [14.143 show\_decal\_debug](#show_decal_debug)
    *   [14.144 show\_fps](#show_fps)
    *   [14.145 show\_lookat](#show_lookat)
    *   [14.146 show\_placeholders](#show_placeholders)
    *   [14.147 show\_running\_temp\_bonus](#show_running_temp_bonus)
    *   [14.148 show\_temperature](#show_temperature)
    *   [14.149 show\_tod\_slider](#show_tod_slider)
    *   [14.150 show\_unknown\_timeofday](#show_unknown_timeofday)
    *   [14.151 simulate\_separate\_builds](#simulate_separate_builds)
    *   [14.152 skip\_delay\_spawn\_audio](#skip_delay_spawn_audio)
    *   [14.153 skip\_fade\_on\_load](#skip_fade_on_load)
    *   [14.154 snowpatch](#snowpatch)
    *   [14.155 snowshelter](#snowshelter)
    *   [14.156 story](#story)
    *   [14.157 stow\_item](#stow_item)
    *   [14.158 suppress\_blizzards](#suppress_blizzards)
    *   [14.159 suppress\_frostbite](#suppress_frostbite)
    *   [14.160 suppress\_hypothermia](#suppress_hypothermia)
    *   [14.161 survey](#survey)
    *   [14.162 survey\_clear](#survey_clear)
    *   [14.163 teleport](#teleport)
    *   [14.164 texel\_density](#texel_density)
    *   [14.165 texture\_streaming\_budget](#texture_streaming_budget)
    *   [14.166 texture\_streaming\_caching](#texture_streaming_caching)
    *   [14.167 threedaysofnight](#threedaysofnight)
    *   [14.168 threedaysofnight\_completetimer](#threedaysofnight_completetimer)
    *   [14.169 threedaysofnight\_removedayoverride](#threedaysofnight_removedayoverride)
    *   [14.170 threedaysofnight\_resetbadgeprogress](#threedaysofnight_resetbadgeprogress)
    *   [14.171 threedaysofnight\_setday](#threedaysofnight_setday)
    *   [14.172 threedaysofnight\_settransitiontoday](#threedaysofnight_settransitiontoday)
    *   [14.173 timeofday\_display](#timeofday_display)
    *   [14.174 toughclothes](#toughclothes)
    *   [14.175 trialmode](#trialmode)
    *   [14.176 trust\_add](#trust_add)
    *   [14.177 trust\_value\_list](#trust_value_list)
    *   [14.178 turbo\_weather](#turbo_weather)
    *   [14.179 ui\_height](#ui_height)
    *   [14.180 ui\_size](#ui_size)
    *   [14.181 ui\_width](#ui_width)
    *   [14.182 ultimatecamera\_fixedstep](#ultimatecamera_fixedstep)
    *   [14.183 unequip\_immediate](#unequip_immediate)
    *   [14.184 use\_best\_gearitem](#use_best_gearitem)
    *   [14.185 use\_legacyloading](#use_legacyloading)
    *   [14.186 version: show uConsole version](#version:_show_uConsole_version)
    *   [14.187 voice\_female](#voice_female)
    *   [14.188 voice\_male](#voice_male)
    *   [14.189 vsync](#vsync)
    *   [14.190 weather\_usejobsystem](#weather_usejobsystem)
    *   [14.191 xpmode](#xpmode)
    *   [14.192 xpmode\_keep\_inventory](#xpmode_keep_inventory)

### Usage

*   F1 key : Open console screen
*   Up/Down key : Command history
*   Tab key : Autocomplete while typing a command
*   help command : List all commands
*   Syntax of commands:
    *   Command \[parameter1\] \[parameter2\]
    *   Command \[parameter1\] , \[parameter2\]
        *   Insert a space or comma between parameter 1 and parameter 2.
    *   Command and parameter characters can be uppercase or lowercase.

  

### CONDITION

#### set\_condition

*   **Syntax:** set\_condition \[_Percentage_\]
*   **Example:** set\_condition 78.9

#### set\_cold

*   **Syntax:** set\_cold \[_Percentage_\]
*   **Example:** set\_cold 90

#### set\_fatigue

*   **Syntax:** set\_fatigue \[_Percentage_\]
*   **Example:** set\_fatigue 90

#### set\_thirst

*   **Syntax:** set\_thirst \[_Percentage_\]
*   **Example:** set\_thirst 90

#### set\_hunger

*   **Syntax:** set\_hunger \[_Percentage_\]
*   **Example:** set\_hunger 90

#### get\_condition

*   Display the current condition value in the console window

#### get\_cold

*   Display the current cold value in the console window

#### get\_fatigue

*   Display the current fatigue value in the console window

#### get\_thirst

*   Display the current thirst value in the console window

#### get\_hunger

*   Display the current hunger value in the console window

  

  

### TIME

#### set\_time

*   Change the time, but only changes the position of the sun. Will not advance time.
*   Syntax: set\_time \[_Integer_\]
*   Examples:
    *   Set\_time 7
        *   7:00 am, Sunrise
    *   Set\_time 12
        *   Noon
    *   Set\_time 19
        *   19:00 , Sunset

#### timescale

*   Change the game speed multiplier. Affects all speeds such as sun speed, player speed, wildlife speed, etc.
*   **Syntax:** timescale \[_Multiplier_\]
*   **Examples:**
    *   timescale 2
        *   Game time is processed at 200% of normal speed.
    *   timescale 0.1
        *   Game time is processed at 10% of normal speed.

#### pass\_time

*   Same as the pass time of the radial menu.
*   Syntax: pass\_time \[_Hours_\]
*   Example: pass\_time 2
    *   2 hours pass

#### timeaccelarate

*   Accelerates a specified number of minutes, similar to the pass time when waiting for the snow to melt.
*   **Syntax:** timeaccelarate \[_Minutes_\]
*   **Example:** timeaccelarate 15
    *   Accelerate for 15 minutes.

  

### WEATHER

#### set\_weather

*   Set weather.
*   **Syntax:** set\_weather \[_WeatherName_\]
    *   WeatherName
        *   clear
        *   clear\_aurora
        *   dense\_fog
        *   light\_fog
        *   light\_snow
        *   heavy\_snow
        *   blizzard
        *   partly\_cloudy
        *   cloudy
*   **Examples:**
    *   set\_weather clear
*   **Refer to:** lock\_weather

#### lock\_weather

*   Locks the weather to a specific type weather.
*   **Refer to:** set\_weather.
*   **Syntax:** lock\_weather blizzard

#### lock\_weather\_instant

*   Operates the same as lock\_weather, but without the gradual transition from one weather type to another.
*   **Refer to:** lock\_weather

#### next\_weather

*   Change to the next weather.

#### next\_weatherset

*   Change to the next weatherset.
*   Weatherset example:
    *   HEAVYSNOW\_LAKE.
        *   00\_\_\_LightSnow
        *   01\_\_\_HeavySnow
        *   002\_\_\_LightSnow

#### random\_weather

*   Sets and locks a random weather, this can also include Toxic fog, which is never set in a normal game

#### debug\_weather

*   Display weather data on OSD

  

#### set\_wind

*   Set wind.
*   **syntax:** set\_wind \[_WindName_\] \[_WindDir_\]
    *   WindName
        *   calm
        *   slightly\_windy
        *   windy
        *   very\_windy
    *   WindDir
        *   n
        *   s
        *   w
        *   e
        *   nw
        *   ne
        *   sw
        *   se
*   **Examples:**
    *   set\_wind windy s
    *   set\_wind windy,s

#### set\_wind\_immediate

*   Set wind, immediate.
*   **Refer to:** set\_wind

#### lock\_wind

*   Lock wind.
*   **Refer to:** set\_wind

  

#### lock\_temperature

*   **syntax:** lock\_temperature \[Value\]
*   **Examples:**
    *   lock\_temperature 10
    *   lock\_temperature -2.9

#### fog\_scale

*   Change the fog multiplier for the game.
*   **syntax:** fog\_scale \[_Multiplier_\]
*   **Examples:**
    *   fog\_scale 1
        *   Default fog
    *   fog\_scale 2.5
        *   250% fog
    *   fog\_scale 0
        *   No fog

#### aurora

*   Triggers Aurora event (has no effect during daylight, active past midnight to morning (0000-0700)

#### force\_aurora

*   Immediately set the time to midnight and make the weather aurora.

#### force\_aurora\_duration

*   Forces aurora for specified duration in hours

#### force\_aurora\_immediate

*   Forces the end of an aurora

#### enable\_aurorafields

*   ?

#### set\_aurora\_cine\_colours

*   ?

  

### SKILL

#### skill\_archery

*   Set skill points to the specified value.
*   **Syntax:** skill\_archery Value
*   **Example:** Skill\_archery 50
    *   Archery skill becomes level 3 and 10 points are left over. This is because players only need 40 points to reach level 3 archery skill.

#### skill\_archery\_level

*   Set skill level to the specified value.
*   **Syntax:** Skill\_archery\_level Value
*   **Example:** Skill\_archery\_level 3
    *   Archery skill becomes level 3.

#### skill\_carcassharvesting

*   Lets you get the xp you want for the skill Carcass Harvesting

#### skill\_carcassharvesting\_level

*   Lets you set the level you want for the skill Carcass Harvesting

#### skill\_clothingrepair

*   Lets you get the xp you want for the skill Repairing

#### skill\_clothingrepair\_level

*   Lets you set the level you want for the skill Repairing

#### skill\_cooking

*   Lets you get the xp you want for the skill Cooking

#### skill\_cooking\_level

*   Lets you set the level you want for the skill Cooking

#### skill\_firestarting

*   Lets you get the xp you want for the skill Fire Starting

#### skill\_firestarting\_level

*   Lets you set the level you want for the skill Fire Starting

#### skill\_gunsmithing

*   Lets you get the xp you want for the skill Gun Smithing

#### skill\_gunsmithing\_level

*   Lets you set the level you want for the skill Gun Smithing

#### skill\_icefishing

*   Lets you get the xp you want for the skill Fishing

#### skill\_icefishing\_level

*   Lets you get the xp you want for the skill Fishing

#### skill\_revolver

*   Lets you set the level you want for the skill Revolver

#### skill\_revolver\_level

*   Lets you sset the level you want for the skill Revolver

#### skill\_rifle

*   Lets you get the xp you want for the skill Rifle

#### skill\_rifle\_level

*   Lets you set the level you want for the skill Rifle

#### skill\_toolrepair

*   ?

#### skill\_toolrepair\_level

*   ?

  

### GEARS

#### add

*   Add gears to your inventory.
*   **Syntax:** add Gear\_Name \[Quantity\] \[Condition\]
    *   You can only use \[Quantity\] for gears that are stacked in your inventory.
    *   The letters in the gear name can be either uppercase or lowercase.
*   **Example:**
    *   add tinder 10
        *   Add 10 tinders to your inventory.
        *   They are all the same, ADD TINDER 10 , add TiNdeR 10 , Add gear\_tinder 10 , etc.
    *   add lantern 1 100
        *   Add one 100% condition storm lantern to your inventory.

*   **Refer to:** [gear name](/wiki/Gear_Name "Gear Name") page. The gear name can omit the prefix "gear\_".

#### add\_all\_gear

*   Add all gear (Too heavy)

#### add\_type

*   ?

#### gear\_add

*   Same as the add command.

#### gear\_add\_type

*   Same as the add\_type command.

  

#### bow

*   Give you a bow and 100 arrows

#### flaregun

*   Gives you a flare gun and 100 flare shells

#### revolver

*   Gives you a revolver and 100 ammos

#### rifle

*   Gives you a rifle and 100 ammos

  

  

### HEALTH

#### afflictions

*   gives you every affliction

#### afflictions\_cure

*   cures every affliction

#### afflictions\_nofx

*   Give you every affliction but with no sound

  

#### blood\_loss

*   Gives you blood loss

#### blood\_loss\_cure

*   cures blood loss

#### blood\_loss\_no\_damage

*   give you blood loss without any condition lost

#### blood\_loss\_nofx

*   give you bloodloss wihtout any sound

#### brokenrib

*   give you broken ribs

#### brokenrib\_cure

*   cures broken ribs

#### brokenrib\_minor

*   ?

#### burns

*   Gives you burns

#### burns\_cure

*   Cures burns

#### burns\_electric

*   Give you bruns(electric ones)

#### burns\_electric\_cure

*   cure burns made by electric objects(wires)

#### burns\_electric\_nofx

*   gives you bruns(electric ones) without sounds

#### burns\_nofx

*   gives you burns without sounds

#### cabinfever

*   gives you cabinfever

#### cabinfever\_cure

*   cures cabinfever

#### cabinfever\_nofx

*   give cabin fever without any sound

#### dysentery

*   gives you dysentery

#### dysentery\_cure

*   cures dysentery

#### dysentery\_nofx

*   give you dysentery without sounds

#### food\_poison

*   Gives you the affliction Food Poisoning

#### food\_poison\_cure

*   Cures Food Poisoning

#### food\_poison\_nofx

*   Gives you Food Poisoning without any sounds

#### frostbite

*   Gives you the affliction Frostbite

#### frostbite\_cure

*   Cures your Frostbite which is the only way to cure Frostbite

#### frostbite\_nofx

*   Gives you frostbite without any sound

#### hypothermia\_cure

*   Cures the affliction Hypothermie

#### hypothermia\_nofx

*   Gives you Hypothermia without making any sounds

#### infection

*   Gives you the affliction Infection

#### infection\_cure

*   Cures the affliction Infection

#### infection\_nofx

*   Gives you Infection without any sounds

#### infection\_risk

*   Gives you Infection Risk

#### infection\_risk\_constant

*   ?

#### infection\_risk\_cure

*   Cures Infection Risk

#### infection\_risk\_nofx

*   Gives you Infection Risk without any sound (Same thing)

#### parasites

*   Gives you the affliction Parasites

#### parasites\_cure

*   Cures the affliction Parasites

#### parasites\_nofx

*   Gives you Parasites without any sound

#### parasites\_risk

*   Gives you Parasite Risk

#### parasites\_risk\_nofx

*   Gives you Parasite Risk without any sounds

#### sprain\_ankle

*   Gives you Sprained Ankle (without Pain)

#### sprain\_ankle\_cure

*   Cures the affliction Sprained Ankle

#### sprain\_ankle\_nofx

*   Gives you Sprained Ankle without any sounds

#### sprain\_ankle\_nofx\_unique

*   Gives you the old Sprained Ankle (2018 Versions etc.)

#### sprain\_wrist

*   Gives you Sprained Wrist (without Pain)

#### sprain\_wrist\_cure

*   Cures the affliction Sprained Wrist

#### sprain\_wrist\_nofx

*   Gives you Sprained Wrist without any sounds

#### buffs\_add\_all

*   Adds all the buffs that are available in the game (Well Fed , Warming etc.

#### buffs\_lose\_all

*   Makes you lose all your buffs that you have (Well Fed , Warming etc.)

#### well\_fed

*   Gives you the Well Fed buff that you will receive after staying above 0 calories for three days

  

  

### DATA

#### autosave

*   Enables autosave

#### save

*   Save

#### save\_view

*   ?

#### enable\_saveload

*   enable story mode saving and loading

#### episode\_complete

*   completes a episode

#### episode\_continue

*   continues a episode

#### episode\_unlock

*   unlock a episode

  

#### feat\_blizzardwalker

*   gives you the feat
*   **Syntax:** feat\_blizzardwalker \[_Percentage_\]
*   **Examples:** feat\_blizzardwalker 0; feat\_blizzardwalker 0.95; feat\_blizzardwalker 1

#### feat\_booksmarts

*   gives you the feat

#### feat\_coldfusion

*   gives you the feat

#### feat\_efficientmachine

*   gives you the feat

#### feat\_experttrapper

*   gives you the feat

#### feat\_firemaster

*   gives you the feat

#### feat\_freerunner

*   gives you the feat

#### feat\_set\_enabled

*   This enables Feat Progress if your in Custom

#### feat\_snowwalker

*   gives you the feat

#### feat\_straighttoheart

*   gives you the feat

#### feat\_unlock\_all

*   Unlocks all feats

  

#### achievement\_unlock

*   Unlock every badge in the game

#### reset\_steam\_achievements

*   ?

  

### SYSTEM

#### decayscale

*   Decay is X times normal speed.
*   **Syntax:** decayscale \[_Value_\]
*   **Example:** decayscale 100

#### fly

*   Fly mod (Enable/Disable)
    *   WASD key : move
    *   E key : Ascending
    *   Q key : Descending
    *   Space key : landing
    *   Left mouse button : Speed up
    *   Right mouse button : Speed down

#### unlimited\_sprint

*   You get Unlimited Sprint until you enter a building

#### force\_gear\_weight

*   Set gear weight to the specified value regardless of your actual luggage.
*   **Syntax:** force\_gear\_weight _Number_
    *   Number: kg (kilogram)
*   **Examples:** force\_gear\_weight 12.3
*   **Refer to:** reset\_forced\_gear\_weight

#### reset\_forced\_gear\_weight

*   Refer to: force\_gear\_weight

#### ghost

*   Ghost mode (Enable/Disable)
*   All wildlife does not notice you.

#### enableghost

*   Basically the command ''ghost''

#### god

*   God mode (Enable/Disable)
*   All conditions are cured immediately, and it give you same effect as neverdie and unlimited\_sprint command.

#### map\_enablegps

*   Show your current location on the map (Enable/Disable)

#### map\_reveal

*   Reveal a map of the current region

#### map\_screenshot

*   ?

#### map\_unlock\_region

*   ?

#### mapmarker\_add

*   ?

#### mapmarker\_remove

*   ?

#### pos

*   Returns the player's current position in the console window.
*   **Return value syntax:** \[X / Z / Y\]
    *   Z is elevation

#### warp

*   Moves to the position specified by the XYZ coordinates in the game.
*   **Syntax:** warp \[_positionX, positionZ, positionY_\]
    *   Position Z is elevation.
*   **Examples:**
    *   warp -69, 139, 27
        *   Warp to the radio control hut, if you are in Bleak Inlet. ([Map](https://steamuserimages-a.akamaihd.net/ugc/772863840221274598/CBECCAFB6EE7962E3477B0B0C823AD9C7395F71D/))
        *   Note that this can't take you to another map. If you are not in Bleak Inlet and type warp -69, 139, 27 you will end up at wherever those coordinates happen to be on your current map.

#### tp

*   Moves to the position specified by the XYZ or XY coordinates in the game.
*   This command is similar to warp command, but you can omit the Z. The player will automatically stick to the ground.
*   **Syntax:** warp _positionX ,_ \[_positionZ ,_\] _positionY_
    *   Position Z is elevation.
*   **Examples:**
    *   tp -69, 139, 27
    *   tp -69 27

#### scene

*   Load the scene. This is a command like teleporting to any outdoor / indoor, but **do not use** **it** for normal gameplay, just use it for debugging purposes. It will reset **your inventory** and **days survived**.
*   **Syntax:** scene _Scene\_Name_
    *   scene name list : [https://github.com/ds5678/ModComponent/blob/master/docs/Scenes.md](https://github.com/ds5678/ModComponent/blob/master/docs/Scenes.md)
*   **Examples:**
    *   scene WhalingStationRegion
    *   scene ConvenienceStoreA

#### scene\_list

*   Return scene name list in the console window.
*   Ignore the ones with suffixes like \_SANDBOX, \_STORY or \_LIGHT, those are scene "layers" that load on top of base ones.

#### scene\_name

*   Return the name of your current scene in the console window.

  

#### search

*   **usage:** search <command>
*   **Example:** search get
    *   **Result:**
        *   **get**\_cold
        *   **get**\_condition
        *   **get**\_fatigue
        *   **get**\_thirst
        *   **get**\_hunger
        *   **get**\_game\_state
        *   texture\_streaming\_bud**get**

#### quit

*   Basically Alt + F4

#### clear

*   clears uConsole history without confirmation

  

### SPAWN

#### spawn\_aurorabear

*   Spawn a aurora bear in front of you

#### spawn\_aurorawolf

*   Spawn a aurora wolf in front of you

#### spawn\_bear

*   Spawn a bear in front of you

#### spawn\_bear\_challenge

*   Spawns the Bear from the Hunted Challange

#### spawn\_bear\_old

*   Spawns the Old Bear from Episode Two

#### spawn\_grey\_wolf

*   Spawn a timber wolf in front of you

#### spawn\_grey\_wolf\_aurora

*   Spawn a aurora timber wolf in front of you

#### spawn\_moose

*   Spawn a moose in front of you

#### spawn\_rabbit

*   Spawn a rabbit in front of you

#### spawn\_stag

*   Spawn a stag (deer) in front of you

#### spawn\_wolf

*   Spawn a wolf in front of you

  

### FORCE

#### force\_crouch

*   Force crouching. (Enable/Disable)
*   The player will not be able to stand up.

#### force\_fire\_starting\_success

*   Force fire starting success. (Enable/Disable)

#### force\_gc

*   ?

#### force\_gc\_verbose

*   ?

#### force\_howl

*   ?

#### force\_jam

*   The revolver or rifle is forcibly jammed.

#### force\_no\_jam

*   The revolver or rifle never jam.

#### force\_limp

*   Force limp. (Enable/Disable)
*   The player will not be able to run.

#### force\_limp\_slow

*   Force limp and slow. (Enable/Disable)
*   The player will not be able to run. The player is slowed down.

  

#### force\_mobility\_reduction

*   ?

#### force\_no\_random\_sprain

*   Never random sprain. (Enable/Disable)

#### force\_no\_sprainwrist

*   Never sprain wrist. (Enable/Disable)

#### force\_skip\_enabled

*   ?

#### force\_sleep\_length

*   Force the length of time sleep. (Enable only once.)
*   **Syntax:** force\_sleep\_length \[_Number_\]
*   **Example:** force\_sleep\_length 2
    *   When the player sleeps, the sleep time is 2 hours regardless of the UI operation.

  

#### force\_walk

*   Force walk. (Enable/Disable)
*   The player will not be able to run.

  

  

### DEBUG

#### debug\_ai

*   ?

#### debug\_ai\_closestonly

*   ?

#### debug\_ai\_lite

*   ?

#### debug\_ai\_spawn

*   ?

#### debug\_ai\_states

*   ?

#### debug\_allowed\_to\_save\_verbose

*   ?

#### debug\_asset\_bundles

*   ?

#### debug\_bearhuntredux

*   ?

#### debug\_camera

*   ?

#### debug\_clothing

*   tells all clothing you have on you

#### debug\_damage

*   ?

#### debug\_dialogue

*   ?

#### debug\_heavy\_breathing

*   ?

#### debug\_keyboard\_shortcuts

*   ?

#### debug\_mission

*   ?

#### debug\_navmesh

*   ?

#### debug\_npc

*   ?

#### debug\_phone

*   ?

#### debug\_player

*   ?

#### debug\_position

*   ?

#### debug\_projectile

*   ?

#### debug\_radialspawning

*   ?

#### debug\_story\_hud

*   ?

#### debug\_struggle

*   ?

#### debug\_text\_hide

*   ?

#### debug\_text\_show

*   ?

#### debug\_timer

*   ?

#### debug\_view\_mode

*   ?

#### debug\_voice\_ui

*   ?

#### debug\_voice\_verbose

*   ?

#### debug\_wolfhowl

*   ?

  

### OTHER COMMANDS

#### ai\_batchgroundraycast

*   ?

#### ai\_continuouscollision

*   ?

#### ai\_feeding\_test

*   ?

#### almanac\_debug

*   ?

#### atlas\_sd

*   ?

#### audiospline\_usejobsystem

*   ?

#### bear\_hunt\_redux

*   Begins the bear event.Use to debug it

#### bearhuntredux\_encounter\_activate

*   Redux bear activate

#### bearhuntredux\_encounter\_last

*   jumps to the last bear encounter

#### bearhuntredux\_encounter\_poststrugglemode

*   Used for Story Mode (Wintermute) you can get in the fight situation with the Bear

#### bearspear

*   Gives you the bear spear

#### blueprint\_unlock

*   Unlocks a blueprint(story)

#### breakdown\_all

*   All destructible objects in the current zone disappear.

#### capture

*   (???)Screenshots(???)

#### capture\_anim

*   ?

#### capture\_farclip

*   ?

#### capture\_framerate

*   ?

#### capture\_lighting

*   ?

#### capture\_lighting\_all

*   ?

#### capture\_mode

*   ?

#### capture\_toggle

*   ?

#### challenge\_complete

*   ?

#### challenge\_complete\_all

*   completes all challenges

#### character\_splitstep\_optimization

*   ?

#### cinematic\_fade\_blackout

*   ?

#### clear\_force\_sleep\_length

*   ?

#### close\_ui

*   ?

#### container\_test

*   ?

#### create\_jump

#### crow\_flyover\_test

*   Generate an animation of crows flying away.

#### damage\_multiplier

*   Adjusts the damage taken during wolf struggles.

#### deferred\_rendering

*   ?

#### dialogue\_assign

*   ?

#### dialogue\_logchoices

*   ?

#### dialogue\_setanimationparameter

*   ?

#### dialogue\_setanimationstate

*   ?

#### dialogue\_setframing

*   ?

#### disable\_ai

*   ?

#### disable\_aim\_breathing

*   Aim is unaffected by panting from a depleted sprint meter.

#### disable\_aim\_depth\_of\_field

*   Disables the blurring at the edges of the screen while aiming.

#### disable\_aim\_shake

*   Aim doesn't jerk erratically when freezing.

#### disable\_aim\_stamina

*   Aiming stamina meter doesn't decrease when aiming the rifle. (Bow aiming still depletes.)

#### disable\_aim\_sway

*   ?

#### disable\_ambient\_sway

*   Disables the ambient subtle figure-8 swaying motion of the camera.

#### disable\_invalid\_ai

*   ?

#### drop\_lit\_item\_in\_hands

*   Equipped torch or lantern is placed on the ground at your feet. Will cause some glitchy effects if used with an equipped weapon.

#### drop\_scatter\_item\_in\_hands

*   Causes equipped item to be dropped on the ground some distance away.

#### dump\_mission\_objects

*   ?

#### dump\_weapon\_ids

*   Displays the ID # for each weapon.

#### exception\_test

*   ?

#### fade\_in

*   Makes your screen black

#### fade\_out

*   ?

#### fade\_out\_immediate

*   ?

#### fancy

*   Affects how far into the distance high detail objects are rendered. Larger objects like trees will render from farther distances than grass. "fancy 50000" seems to be the maximum. May cause peformance issues on lower end machines!

#### farclip

*   ?

#### fatigue\_locked

*   ?

#### forward\_rendering

*   ?

#### fphands

*   ?

#### fphands\_mesh

*   ?

#### framerate\_cap

*   ?

#### get\_game\_state

*   ?

#### graphics\_version

*   ?

#### help: usage: help \[command\]

*   ?

#### hide\_testbuild\_watermark

*   ?

#### hunted2\_endgame

*   ?

#### hypothermia

*   ?

#### invulnerable

*   Condition locked at 100%. You can still suffer from afflictions, or frozen clothing.

#### is\_mission\_active

*   ?

#### knowledge\_dump

*   ?

#### knowledge\_unlock

*   ?

#### lamp\_infinite

*   Currently equipped lantern consumes no fuel.

#### lang

*   ?

#### leanto

*   ?

#### lighting\_preview

*   ?

#### list\_unexplored\_interiors

*   ?

#### loadfadeout

*   ?

#### loadpriority

*   ?

#### lock\_player

*   ?

#### lod\_bias

*   ?

#### log\_all\_faithful\_cartographer

*   ?

#### log\_faithful\_cartographer

*   ?

#### makestrugglepartnerflee

*   Immediately ends the current struggle. Wolves will flee although damage already inflicted remains. Bears will simply walk away and inflict no damage.

#### menublur

*   ?

#### mission\_add

*   ?

#### mission\_add\_filter\_tags

*   ?

#### mission\_jump

*   ?

#### mission\_remove

*   ?

#### mission\_remove\_filter\_tags

*   ?

#### mj

*   ?

#### neverdie

*   Suffer afflictions and condition damage, but you will not die if your condition reaches 0%.

#### npc\_bloodloss

*   ?

#### npc\_conditionupdate

*   ?

#### npc\_disable\_conditions

*   ?

#### npc\_goto

*   ?

#### npc\_goto\_marker

*   ?

#### npc\_invulnerable

*   ?

#### outdoorsceneroot\_cache

*   ?

#### phone\_startringing

*   ?

#### phone\_stopringing

*   ?

#### physics\_autosync

*   ?

#### play\_dd

*   ?

#### play\_exploremusic

*   ?

#### play\_fp\_cinematic

*   ?

#### play\_movie

*   ?

#### play\_movie\_alpha

*   ?

#### play\_movie\_alpha\_ext

*   ?

#### play\_sorrowmusic

*   ?

#### play\_sound

*   ?

#### play\_soundlogduration

*   ?

#### play\_timeline

*   ?

#### play\_unistorm\_anim

*   ?

#### play\_voice

*   ?

#### player\_stunned

*   ?

#### popup

*   ?

#### postprocess\_globaloptim

*   ?

#### pulse\_electrocution

*   ?

#### pulse\_pain

*   ?

#### pulse\_stim

*   ?

#### random\_voice

*   Plays a random line as if you had just picked up an item.

#### record\_fps

*   ?

#### rejump

*   ?

#### restore\_view

*   ?

#### rumble

*   ?

#### safezone

*   ?

#### sandbox

*   ?

#### set\_blur\_level

*   ?

#### set\_cinematicproperty

*   ?

#### set\_elapsed\_hours

*   ?

#### set\_fixeddeltatime

*   ?

#### set\_hours\_played

*   ?

#### set\_image\_filter

*   ?

#### set\_jump\_creation

*   ?

#### set\_min\_airtemp

*   ?

#### set\_quality

*   ?

#### set\_slowdown\_hold

*   ?

#### set\_spawn

*   ?

  

#### shader\_toggle

*   ?

#### shadow\_cascades

*   ?

#### shake\_camera

*   ?

#### show\_calories

*   ?

#### show\_coords

*   ?

#### show\_days\_survived

*   ?

#### show\_decal\_debug

*   ?

#### show\_fps

*   ?

#### show\_lookat

*   ?

#### show\_placeholders

*   ?

#### show\_running\_temp\_bonus

*   ?

#### show\_temperature

*   ?

#### show\_tod\_slider

*   ?

#### show\_unknown\_timeofday

*   ?

#### simulate\_separate\_builds

*   ?

#### skip\_delay\_spawn\_audio

*   ?

#### skip\_fade\_on\_load

*   ?

#### snowpatch

*   ?

#### snowshelter

*   ?

#### story

*   ?

#### stow\_item

*   ?

#### suppress\_blizzards

*   ?

#### suppress\_frostbite

*   ?

#### suppress\_hypothermia

*   ?

#### survey

*   Reveals the area on the map immediately around you, as if you'd just surveyed with charcoal.

#### survey\_clear

*   Clears all surveyed areas and resets the map to black.

#### teleport

*   ?

#### texel\_density

*   ?

#### texture\_streaming\_budget

*   ?

#### texture\_streaming\_caching

*   ?

#### threedaysofnight

*   ?

#### threedaysofnight\_completetimer

*   ?

#### threedaysofnight\_removedayoverride

*   ?

#### threedaysofnight\_resetbadgeprogress

*   ?

#### threedaysofnight\_setday

*   ?

#### threedaysofnight\_settransitiontoday

*   ?

#### timeofday\_display

*   ?

#### toughclothes

*   Adds and equips a set of very durable clothing items

#### trialmode

*   ?

#### trust\_add

*   ?

#### trust\_value\_list

*   ?

#### turbo\_weather

*   ?

#### ui\_height

*   ?

#### ui\_size

*   ?

#### ui\_width

*   ?

#### ultimatecamera\_fixedstep

*   ?

#### unequip\_immediate

*   ?

#### use\_best\_gearitem

*   ?

#### use\_legacyloading

*   ?

#### version: show uConsole version

*   ?

#### voice\_female

*   Changes your character to Female (Astrid)

#### voice\_male

*   Changes your character to Male (Will)

#### vsync

*   ?

#### weather\_usejobsystem

*   ?

#### xpmode

*   Switch the experience mode while a survival game is currently underway. i.e. "xpmode pilgrim", "xpmode interloper" etc.

#### xpmode\_keep\_inventory

*   ?