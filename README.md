<div align="center">
🌈 RGB LED Control Using Potentiometer</div>
📖 Overview

This project demonstrates RGB LED color control using a potentiometer and Arduino Uno in Proteus.

The potentiometer position determines the LED color:

* 🔴 Left Position → Red
* 🟢 Center Position → Green
* 🔵 Right Position → Blue

The selected color and potentiometer value can also be monitored through the Virtual Terminal.
<hr>
<p align="center">
  <img src="Screenshot%202026-06-21%20at%2015.56.39.png" width="700">
</p>

<hr>
✨ Features

* RGB LED Control
* Potentiometer Based Color Selection
* Real-Time Analog Reading
* Virtual Terminal Monitoring
* Arduino Uno Simulation
* Proteus Implementation

<hr>

🔧 Components Used

* Arduino Uno R3
* RGB LED (Common Cathode)
* Potentiometer
* Resistors (220Ω)
* Virtual Terminal
* Proteus 8 Professional
<hr>
Pin Configuration
<table>
  <tr>
    <th>Component</th>
    <th>Arduino Pin</th>
  </tr>
  <tr>
    <td>Potentiometer</td>
    <td>A0</td>
  </tr>
  <tr>
    <td>Red LED</td>
    <td>D11</td>
  </tr>
  <tr>
    <td>Green LED</td>
    <td>D10</td>
  </tr>
  <tr>
    <td>Blue LED</td>
    <td>D9</td>
  </tr>
  <tr>
    <td>Virtual Terminal RXD</td>
    <td>Arduino TX (D1)</td>
  </tr>
  <tr>
    <td>Virtual Terminal TXD</td>
    <td>Arduino RX (D0)</td>
  </tr>
</table>
<hr>
⚙️ Working Principle

1. Arduino reads the potentiometer value using analog input A0.
2. The analog range (0–1023) is divided into three sections.
3. Depending on the potentiometer position:
    * Left → Red
    * Center → Green
    * Right → Blue
4. The selected color is displayed on the RGB LED.
5. The potentiometer value is shown on the Virtual Terminal.

<hr>

💻 Software Used

* Arduino IDE
* Proteus 8 Professional
<hr>
Developed By
<div align="center">
<h1 style="color:#0A66C2;">Pritam Kumar Gupta</h1>  
</div>
