# Overview

The GamsPlugins architecture is built on the Unreal Engine plugin architecture and the interaction of standardized GAMS and MADARA classes, entities, and tools with other libraries, such as machine learning libraries, verification libraries and tools, etc. On this page, we'll try to help you visualize how the pieces fit together and where to find information and documentation on architecture that you may be interested in.

---

# Top Level View

![GamsPlugins Top Level Architecture](https://imgur.com/IY7F5AH.png)

---

# Plugin Roles

## MadaraLibrary Plugin

The MadaraLibrary Plugin encapsulates the [MADARA middleware](http://madara.ai) and provides knowledge sharing and networking solutions for autonomous agents to interact with each other and with any external processes or people that may be interested in reading from or writing to agent state. MADARA provides both the main game knowledge base and any networked transports (default is multicast) which can be configured through the `Contents/Scripts/transport_settings.mf` script file. MADARA provides a lot of qos settings for KB, network, and threading interactions and includes many useful features such as state checkpointing to and recovery from files. MADARA KB interactions are highly optimized to complete in nanoseconds within the same machine, which helps with scaling the number of collaborative agents in Unreal Engine to thousands of participants.

## GamsLibrary Plugin

The GamsLibrary Plugin encapsulates the [GAMS middleware](http://gams.ai) and primarily provides multi-agent command and control as well as algorithm and platform encapsulation and standardization. GAMS is built on MADARA and consequently, the GamsLibrary Plugin depends on the MadaraLibrary Plugin. Algorithms creates in GAMS will run on any GAMS-compliant driver for a platform, which itself can be as simple as an encapsulation of existing move-to and rotate-to functionality that already exists on a robotic system or simulated system.