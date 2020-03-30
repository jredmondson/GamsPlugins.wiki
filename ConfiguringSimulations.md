Wiki: [Installation](Installation) | [Architecture](Architecture) | Configuring

---

# Overview

Simulations are instrumented from MADARA KaRL files that are located within the `Content/Scripts` directory. In this wiki, we will dive into a description of what each of the files and variables mean and how they configure algorithms, platforms, and controllers within the Unreal Engine simulation.

---

# Settings Interaction View

![Settings Interaction with GamsPlugins](https://imgur.com/KpLB3rK.png)

---

# Table of Contents
  * [File: sim_settings.mf](#file-sim_settingsmf)
    * [Var: controller.hz](#var-controllerhz)
    * [Var: game.delay](#var-gamedelay)
    * [Var: game.hz](#var-gamehz)
    * [Var: gams.log.level](#var-gamsloglevel)
    * [Var: karl_files](#var-karl_files)
    * [Var: platform.max_speed](#var-platformmax_speed)
    * [Var: level](#var-level)
    * [Var: madara.log.level](#var-madaraloglevel)
    * [Var: platform.animate](#var-platformanimate)
    * [Var: platform.type](#var-platformtype)
    * [Var: swarm.size](#var-swarmsize)
  * [File: transport_settings.mf](#file-transport_settingsmf)

---

# File: sim_settings.mf

[The Default sim_settings.mf file](https://github.com/jredmondson/GamsPlugins/blob/master/Content/Scripts/sim_settings.mf)

The sim_settings.mf file contains the core simulation settings. This can include additional karl files to load on each agent before execution of agent logic begins. Useful variables include `karl_files`, `swarm.size`, `controller.hz`, `level`, `game.hz`, `game.delay`, `platform.type`, and `platform.animate`.

---

## Var: controller.hz

The hertz rate of the GAMS controller that runs the MAPE loop of each agent

```
// set the number of times per second to run the GAMS multicontroller
controller.hz=2.0; // run at 2hz
controller.hz=0.5; // run at 0.5hz (once every 2 seconds)
```

---

## Var: game.delay

The delay in seconds after sim_settings.mf-based initialization before starting the main game loop. This also kicks in after a new map/level is loaded.

```
// delay in seconds before starting animation loop
game.delay=5; // wait for 5 seconds
```

---

## Var: game.hz

The hertz rate of the main game loop. This loop controls animation speed and the transformation of agents in general (e.g., rotation, location, etc.)

```
// set the number of times per second to run the game loop
// can be a fraction of 1 to run slower 
game.hz=30.0; // run at 30hz
game.hz=0.5; // run at 0.5hz (once every 2 seconds)
```

---

## Var: gams.log.level

The minimum logging level for internal logging in GAMS. This log is saved at `Saved/Logs/gams_log.txt`.

---

## Var: karl_files

A MADARA string vector of karl logics to evaluate on each agent that is initialized

```
// note that these files will be loaded by each agent in order
// make sure that your files exist by creating them in the Content directory
karl_files.size=2;
karl_files.0="Scripts/Generic/agent_settings.mf";
karl_files.1="Scripts/Move/line.mf";
```

---

## Var: level

The name of the level to load from Content. It should be fine to just indicate the level name (not the full path). If you want to add maps to select from, please add your map to the `Content/Maps` directory.

```
level="Ocean";              // load the ocean level in Content/Maps
level="Plains";             // plains level
level="PrototypingHighBay"; // prototyping high bay at NRL
level="BasicOutdoors";      // the basic outdoor map with just sky
```

---

## Var: madara.log.level

The minimum logging level for internal logging in MADARA. This log is saved at `Saved/Logs/madara_log.txt`.

---

## Var: platform.animate

If not-zero, animate individual agents. For quadcopters, this typically involves spinning their rotors for thrust. If performance is an issue, set this to 0 (i.e., `platform.animate=0;`) to stop animations for the platforms.

---

## Var: platform.max_speed

If specified, overrides each platform's maximum velocity. This is very useful in slowing things down or normalizing platform speeds, if that is helpful for development.

---

## Var: platform.type

The platform type to use. This is not case sensitive and supports models such as `ArDrone`, `DjiMavic`, `DjiPhantom`, and any other GAMS agent platform supported in Unreal. To use a random model, try keywords such as `random`, `random_quad`, `random_jet`, etc.

```
platform.type="ardrone";
platform.type="ArDrone";     // same effect as above
platform.type="random_quad"; // use a random quadcopter type
platform.type="random_jet";  // use a random jet type
platform.type="random";      // use a random platform type
```

---

## Var: swarm.size

The size of the agent swarm

```
// sets the size of the swarm to initialize in Unreal
swarm.size=100; // create 100 agents
swarm.size=1000; // create 1000 agents
```

---

# File: transport_settings.mf

[The Default transport_settings.mf file](https://github.com/jredmondson/GamsPlugins/blob/master/Content/Scripts/transport_settings.mf)

The game loop contains a knowledge base that may be configured with a MADARA transport to communicate with MADARA-based tools. This includes distributed probing tools like karl that may observe changes to the sim as it runs. The transport_settings.mf is in the standard MADARA format that is accessible from [madara::transport::TransportSettings::save_text](https://madara.readthedocs.io/en/latest/d1/d4e/classmadara_1_1transport_1_1TransportSettings.html#a38165c09d23b824b14128cd6b3bd588d). For debugging purposes, you can view the last transport settings that were loaded and set during your simulation runs by checking the settings file logged at `Saved/Logs/actual_transport_settings.mf`.

The default transport settings file may change from time-to-time but currently configures MADARA for a multicast transport that listens and transmits on multicast ip:port `"239.255.0.1:4150`

---

# Keep Exploring

Wiki: [Installation](Installation) | [Architecture](Architecture) | Configuring