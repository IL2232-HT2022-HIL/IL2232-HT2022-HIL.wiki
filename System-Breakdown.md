# 🚀 The Overall Mission

We will try break down the problem described in the project proposal for this project. There are software parts concerning how to implement the robot framework into the main script of our host PC environment. Additionally, communication strategies between the host PC and the HiL evaluation board will be investigated. There will also be some firmware to be written to complete the full circle. 


## 🎨  Visualisation
<img src="https://github.com/IL2232-HT2022-HIL/IL2232-HT2022-HIL/blob/main/System%20Breakdown/System%20Breakdown/System%20Breakdown.001.jpeg" width="700">


## 🔢 Tasks

There are multiple ways of breaking down this project into smaller pieces, so let's give it a try! 

### 📒 WBS

<img src="https://github.com/IL2232-HT2022-HIL/IL2232-HT2022-HIL/blob/8ec9615b783cd42379972fcac06018ddd30ea740/HIL_WBS-3.png" width="700">

### ⚙️ Hardware

There will be 3 hardware components in total:

**The MCU Development Board**, **the MCU HiL Board** and the **Adapter Board** 

* The MCU Development Board model: [Nucleo-STM32L476RG](https://www.st.com/en/evaluation-tools/nucleo-l476rg.html#).
* The MCU HiL Board model: [Nucleo-STM32F767ZI](https://www.st.com/en/evaluation-tools/nucleo-f767zi.html#featured_resources-0).
* The Adapter Board, which will be self developed.

The Adapter board will be developed in [KiCad 5.1](https://docs.kicad.org/5.1/en/kicad/kicad.html) and with a CAD-program, like Fusion 360, for proper mechanical considerations. See [HARDWARE_DEV](https://github.com/IL2232-HT2022-HIL/HARDWARE_DEV/tree/main/KTH_HIL-adapter_board_1.0) for more details.


How this interface will look will be part of a later task to be completed, once project has been defined properly.

### 🛰️ Ethernet Communication

There will be ethernet communication from the host computer and the MCU HiL Board

