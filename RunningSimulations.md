# Overview

Simulations are instrumented from MADARA KaRL files that are located within the `Content/Scripts` directory. Follows is a description of what each of the files and variables mean.

---

# Table of Contents
  * [File: sim_settings.mf](#file-sim_settingsmf)
    * [Var: controller.hz](#var-controllerhz)
    * [Var: game.delay](#var-gamedelay)
    * [Var: game.hz](#var-gamehz)
    * [Var: karl_files](#var-karl_files)
    * [Var: level](#var-level)
    * [Var: platform.animate](#var-platformanimate)
    * [Var: platform.type](#var-platformtype)
    * [Var: swarm.size](#var-swarmsize)
  * [File: transport_settings.mf](#file-transport_settingsmf)

---

# File: sim_settings.mf

[The Default sim_settings.mf file](https://github.com/jredmondson/GamsPlugins/blob/master/Content/Scripts/sim_settings.mf)

The sim_settings.mf file contains the core simulation settings. This can include additional karl files to load on each agent before execution of agent logic begins. Useful variables include `karl_files`, `swarm.size`, `controller.hz`, `level`, `game.hz`, `game.delay`, `platform.type`, and `platform.animate`.

## Var: controller.hz

The hertz rate of the GAMS controller that runs the MAPE loop of each agent

## Var: game.delay

The delay in seconds after sim_settings.mf-based initialization before starting the main game loop. This also kicks in after a new map/level is loaded.

## Var: game.hz

The hertz rate of the main game loop. This loop controls animation speed and the transformation of agents in general (e.g., rotation, location, etc.)

## Var: karl_files

A MADARA string vector of karl logics to evaluate on each agent that is initialized

## Var: level

The name of the level to load from Content. This should begin with `Maps/`. If you want to add maps to select from, please add your map to the `Content/Maps` directory.

## Var: platform.animate

If not-zero, animate individual agents. For quadcopters, this typically involves spinning their rotors for thrust. If performance is an issue, set this to 0 (i.e., `platform.animate=0;`) to stop animations for the platforms.

## Var: platform.type

The platform type to use. This is not case sensitive and supports models such as `ArDrone`, `DjiMavic`, `DjiPhantom`, and any other GAMS agent platform supported in Unreal. To use a random model, try keywords such as `random`, `randomquad`, `randomair`|`randomaerial`, etc.

## Var: swarm.size

The size of the agent swarm


# File: transport_settings.mf

[The Default transport_settings.mf file](https://github.com/jredmondson/GamsPlugins/blob/master/Content/Scripts/transport_settings.mf)

The game loop contains a knowledge base that may be configured with a MADARA transport to communicate with MADARA-based tools. This includes distributed probing tools like karl that may observe changes to the sim as it runs. The transport_settings.mf is in the standard MADARA format that is accessible from [madara::transport::TransportSettings::save_text](https://madara.readthedocs.io/en/latest/d1/d4e/classmadara_1_1transport_1_1TransportSettings.html#a38165c09d23b824b14128cd6b3bd588d).

The default transport settings file may change from time-to-time but currently configures MADARA for a multicast transport that listens and transmits on multicast ip:port `"239.255.0.1:4150`