# Hi, I'm Holger Navarro

I build assistive devices that turn muscle signals and spoken words into everyday actions. My work combines embedded systems, machine learning and accessible interface design.

[Projects on Hackster](https://www.hackster.io/holgernavarro)

## Featured projects

### [Advanced Gesture Typing Solution](https://github.com/holgernavarro/Advanced_gesture_typing_solution)

**Type and control a mouse with finger gestures.** A MyoWare sensor picks up electrical activity in the forearm. An Arduino Nano RP2040 Connect classifies the gesture and sends it over Bluetooth Low Energy to a Python app. The user can assign characters to gestures or switch to pointer control.

I split the work between the board and the desktop so users can change what a gesture does without retraining the model.

[Arduino firmware](https://github.com/holgernavarro/Advanced_gesture_typing_solution/blob/main/Arduino/Main.ino) · [Python app](https://github.com/holgernavarro/Advanced_gesture_typing_solution/tree/main/GUI) · [Build guide on Hackster](https://www.hackster.io/holgernavarro/advanced-gesture-typing-solution-1481dd)

### [Smart Grain Portioner](https://github.com/holgernavarro/Smart-grain-portioner-for-visually-impaired-people)

**Measure a serving of grain by voice.** I designed this prototype for people with visual impairments. Say “white rice” and a stepper motor rotates the rice compartment into place. A servo then opens the gate to dispense about one cup.

The voice model runs on the Arduino itself, so the dispenser works offline.

[Hardware and testing notes](https://github.com/holgernavarro/Smart-grain-portioner-for-visually-impaired-people#readme) · [Build guide on Hackster](https://www.hackster.io/holgernavarro/smart-grain-portioner-for-visually-impaired-people-cad108)

## What I'm exploring

Both projects use **Edge Impulse** to train models and **Arduino C++** to run them on a microcontroller. I'm interested in how these models perform outside the lab, particularly when a sensor shifts on the forearm or a kitchen gets noisy.
