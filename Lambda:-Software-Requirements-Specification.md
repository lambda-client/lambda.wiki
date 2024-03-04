# λ Software Requirements Specification

## 1 Introduction

The purpose of this document is to outline the requirements for the development of Lambda, a Minecraft Utility mod written in Kotlin. Lambda aims to provide advanced automation and utility features for Minecraft gameplay. It will be built using the Architectury library, enabling development for both Fabric and Forge modding platforms. This document will define the functional and non-functional requirements, as well as the overall architecture and features of Lambda.

## 2 Functional Requirements

### 2.1 Minecraft Version Support

- Lambda shall support Minecraft version 1.19.4 and any subsequent versions.
- Prototype development will be done on version 1.20.4.

### 2.2 Optimization

- Lambda shall be highly optimized for efficient implementation and execution of complex automation tasks.
- Lambda shall focus on relevant features.

### 2.3 Event Bus Integration

#### 2.3.1 Cancelable and Non-Cancelable Events
The event bus shall support both cancelable and non-cancelable events. Cancelable events allow listeners to prevent further propagation of the event, while non-cancelable events do not.

#### 2.3.2 Flexible Event Subscription
Any class shall be able to listen to any event without restrictions.

#### 2.3.3 Listener Priorities
Listeners should have the ability to set priority levels, with higher values indicating higher priority. This prioritization determines the sequence in which listeners are executed when handling events, ensuring that those with higher priority are processed before those with lower priority.

#### 2.3.4 Visibility of Registered Listeners
The event bus shall provide a way to view the registered listeners along with their priorities, allowing developers to inspect and manage event handling.

#### 2.3.5 Synchronous Events with Callbacks
It shall support synchronous events that provide immediate callback information after posting. This is particularly important where suspending functions could block the game thread or are not allowed in the context, such as mixins.

#### 2.3.6 Asynchronous Notification for Non-Cancelable Events
For non-cancelable events with no response feedback, asynchronous notification of subscribers shall be supported. However, this shall only be allowed if subscribers are only reading Minecraft-related data to prevent race conditions.

#### 2.3.7 Thread Invocation Clarity
Developers shall be provided with clear documentation or mechanisms to determine on which thread the listener will be invoked. This is essential for managing concurrency and ensuring thread safety.

### 2.4 Module System

- Lambda shall provide various modules such as flight (enabling player flight), autoeat (automatically eating food), velocity (modifying player knockback), etc.
- Modules shall be enabled or disabled using keybinds defined in the module settings.

### 2.5 Task System

- Lambda shall support linear programming of tasks, allowing for task state control on dedicated threads, enabling suspension in sequenced actions.

### 2.6 Render System

- Interfaces shall be responsive when resizing the window.

#### 2.6.1 Render Pipeline

##### 2.6.1.1 Two Dimensional Renderer (2D)

##### 2.6.1.2 Three Dimensional Renderer (3D)

#### 2.6.2 Graphical User Interface (GUI)

- Lambda shall include a graphical user interface accessible by pressing the default key "Y".
- The GUI shall feature lists of different categories containing modules for easy navigation.
- The GUI should be implementable by a build pattern on an abstract level.
- Configurable with grid snapping.

#### 2.6.3 Heads Up Display (HUD)

- Lambda shall include a HUD that is fully customizable.
- The HUD has an easy to configure edit mode.
- Configurable with grid snapping.

### 2.7 Configuration System

- Lambda shall be capable of saving configurations of modules and settings.
- It shall allow for the management of different configurations during runtime.

### 2.8 Plugin System

### 2.9 Manager System

### 2.10 Command System

### 2.11 Modding Platform Integration

- Lambda shall have a fabric-specific and forge-specific entry point.
- It shall maintain a common project folder structure to abstract Minecraft integration through mixins.

## 3 Non-Functional Requirements

### 3.1 Performance

- Lambda shall be lightweight and have minimal impact on game performance.

### 3.2 Reliability

- Lambda shall operate reliably under various gameplay conditions, with robust error handling and recovery mechanisms.

### 3.3 Usability

- The user interface of Lambda shall be intuitive and user-friendly, ensuring ease of use for players.

### 3.4 Compatibility

- Lambda shall be compatible with other popular mods and modding frameworks within the Minecraft ecosystem.

### 3.5 Security

- Lambda shall not compromise the integrity and security of Minecraft gameplay or the user's system.

## 4 Constraints

- Lambda development shall adhere to the terms and conditions set forth by Mojang AB for Minecraft modding.
- The mod shall comply with the usage policies of Fabric and Forge modding platforms.
- Lambda shall be developed as open source project bound to the GNU General Public License v3.0

## 5 Glossary

- **Architectury**: A modding framework that merges the mappings for fabric and forge to allow support for multiple mod loaders (e.g.: Quilt).
- **Fabric**: A modding framework for Minecraft that allows developers to create mods compatible with the Fabric Loader.
- **Forge**: Another modding framework for Minecraft, providing a platform for mod development and compatibility with the Forge Mod Loader.
- **Mixins**: A library for simple and efficient code injection into Java class files, commonly used in Minecraft modding.

## 6 Revision History

| Version | Date       | Description           | Author        |
|---------|------------|-----------------------|---------------|
| 1.0     | 2024-02-27 | Initial draft         | Constructor   |

This Software Requirements Specification (SRS) outlines the necessary features and specifications for the development of Lambda. It serves as a guide for the development team to ensure the successful implementation of the mod according to the defined requirements.