## Firebot for Elgato Stream Deck

> [!IMPORTANT]
> This project is not affiliated with or endorsed by crowbartools, creators of Firebot.
> <br />
> Please direct bug reports and feature requests to [the issue tracker](https://github.com/dennisrijsdijk/firebot-streamdeck/issues) and support questions to [the Q&A and Support Requests discussion](https://github.com/dennisrijsdijk/firebot-streamdeck/discussions/categories/q-a-and-support).

## Getting Started

### Prerequisites

- Download and install [Firebot](https://firebot.app)
- Download and install [Elgato Stream Deck](https://www.elgato.com/us/en/s/downloads)
- One of:
  - A physical Stream Deck
  - [Stream Deck Mobile](https://www.elgato.com/us/en/s/stream-deck-mobile)

### Installation

Currently, the plugin can be installed by side-loading. Once the plugin releases on Elgato Marketplace, there will be instructions to use the marketplace version.

Download and run the .streamDeckPlugin from [the release](https://github.com/dennisrijsdijk/firebot-streamdeck/releases/tag/v0.8.0.0). A pop-up will appear in the Stream Deck application when installation is finished.

### Actions/Buttons

Currently, the following actions (buttons) are available in the Stream Deck Plugin:
- Run Command: Run a Firebot command, optionally with arguments
- Update Counter: Set or Update (increment/decrement) a Firebot Counter
- Clear Custom Role: Remove all viewers from a Firebot Custom Role
- Set Custom Variable: Set or update a Firebot Custom Variable
- Display Variables: A title-only action used for displaying [Replace Variables](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki#replace-variables)
- Run Preset Effect List: Run a Firebot Preset Effect List with arguments
- Update Queue: Pause, Resume, Toggle, Clear or Trigger (Manual Queues only) a Firebot Effect Queue
- Update Timer: Enable, Disable, Toggle or Clear a Firebot Timer

### Replace Variables

Like Firebot, the Stream Deck Plugin has access to Replace Variables ($vars). In the Plugin, these can be used in the following places:
- Action Titles
- Run Command Action: Arguments
- Update Counter Action: Value
- Set Custom Variable: Value
- Run Preset Effect List: Any Preset List Argument

A list of variables and example usages can be found at the bottom of any action's settings under the "Variables" button.

<img width="521" height="314" alt="Buttons at the bottom of the action settings" src="https://github.com/user-attachments/assets/f7485512-1553-4025-ace5-1f0d5042e710" />
<img width="452" height="732" alt="Replace Variables Window" src="https://github.com/user-attachments/assets/18e5621e-26b4-4574-8af6-55b4feb115bc" />

### Instances

Use Firebot on multiple computers? Make sure to set them up in the instances window. You can open the instances window using the "Instances" button at the bottom of any action's settings. Once multiple instances are set up, you can set an instance at the top of any action's settings window.

<img width="533" height="366" alt="Action Settings showing the instance dropdown and buttons at the bottom of the settings window" src="https://github.com/user-attachments/assets/0cad05be-22de-45d0-b4a8-eb859b590720" /> <img width="452" height="732" alt="Instance Management Window" src="https://github.com/user-attachments/assets/2f88d32e-2714-4aa3-a845-6ff25728b0b4" />


