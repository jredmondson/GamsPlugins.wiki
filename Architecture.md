Wiki: [Installation](Installation) | Architecture | [Configuring](ConfiguringSimulations)

---

# Overview

The GamsPlugins architecture is built on the Unreal Engine plugin architecture and the interaction of standardized GAMS and MADARA classes, entities, and tools with other libraries, such as machine learning libraries, verification libraries and tools, etc. On this page, we'll try to help you visualize how the pieces fit together and where to find information and documentation on architecture that you may be interested in.

---

# Top Level View

![GamsPlugins Top Level Architecture](https://imgur.com/IY7F5AH.png)

----

Table of Contents
=================

   * [Top Level View](#top-level-view)
   * [Plugin Roles](#plugin-roles)
      * [MadaraLibrary Plugin](#madaralibrary-plugin)
      * [GamsLibrary Plugin](#gamslibrary-plugin)
      * [GamsAgents Plugin](#gamsagents-plugin)
      * [Other Plugins](#other-plugins)

---

# Plugin Roles

## MadaraLibrary Plugin

The MadaraLibrary Plugin encapsulates the [MADARA middleware](http://madara.ai) and provides knowledge sharing and networking solutions for autonomous agents to interact with each other and with any external processes or people that may be interested in reading from or writing to agent state. MADARA provides both the main game knowledge base and any networked transports (default is multicast) which can be configured through the `Contents/Scripts/transport_settings.mf` script file. MADARA provides a lot of qos settings for KB, network, and threading interactions and includes many useful features such as state checkpointing to and recovery from files. MADARA KB interactions are highly optimized to complete in nanoseconds within the same machine, which helps with scaling the number of collaborative agents in Unreal Engine to thousands of participants.

You can see diagrams of the core MADARA architecture including interactions between knowledge bases, networks, threads, logging, and other distributed operating system features on the [MADARA Architecture wiki page](https://github.com/jredmondson/madara/wiki/MadaraArchitecture).

---

## GamsLibrary Plugin

The GamsLibrary Plugin encapsulates the [GAMS middleware](http://gams.ai) and primarily provides multi-agent command and control as well as algorithm and platform encapsulation and standardization. GAMS is built on MADARA and consequently, the GamsLibrary Plugin depends on the MadaraLibrary Plugin. Algorithms creates in GAMS will run on any GAMS-compliant driver for a platform, which itself can be as simple as an encapsulation of existing move-to and rotate-to functionality that already exists on a robotic system or simulated system.

You can see diagrams of the core Gams architecture types for interfacing controllers, algorithms, and platforms on the [GAMS Primer wiki page](https://github.com/jredmondson/gams/wiki/GAMS-Primer-%28C%29).

---

## GamsAgents Plugin

The GamsAgents Plugin contains the instantiations of MADARA and GAMS entities that interact with and implement Unreal Engine integrations. This plugin depends on both GamsLibrary and MadaraLibrary and implements common UE entities like PlayerController, Pawns, etc. Most core features are exposed and implemented in the GamsGameInstance class which is recommended to be registered as the GameInstance in your Unreal Engine project.

The GamsGameInstance class holds an instance of the GAMS Multicontroller class, which manages all instances of GAMS agents and their controller scheduling. The Multicontroller is run in its own thread off the main game thread, which is important for performance--we don't want to block anything being rendered if at all possible. The main game thread runs a Timer-based tick that implements the primary agent inner loop. This is necessary because UE requires that any transforms need to take place in the game thread. Consequently, we couldn't put the agent inner platform loop within the Controller Thread but instead have the Inner Loop thread interact with each Agent controller, algorithm, and platform through sharing pose and heading information through the main game knowledge base, as appropriate.

---

## Other Plugins

Other plugins are planned to be added, especially in support of machine learning of sensor feeds (e.g., camera images). Specifically, we are hoping to add support for TensorFlow, OpenCV, OpenPose, and other libraries that will run in a variety of configurations. Our current plans are to have a separate analysis thread that reads buffers from agents cameras and then shares these buffers via shared_ptrs with relevant analytics and ML processing before moving data products into the Game Knowledge Base, which can then be dereferenced and processed by elements of the Agent Platform, saved to disk, etc.

---

# Keep Exploring

Wiki: [Installation](Installation) | Architecture | [Configuring](ConfiguringSimulations)