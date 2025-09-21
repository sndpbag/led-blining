# Arduino LED Blink

A simple Arduino sketch to blink an external LED connected to **pin 13**  
at 1-second intervals.

## Circuit Diagram
- Arduino Digital Pin 13 → 220 Ω resistor → LED anode (long leg)
- LED cathode (short leg) → GND

## Components
- Arduino Uno (or compatible board)
- 1 × LED (any color)
- 1 × 220 Ω resistor
- Jumper wires & breadboard

## Code
The sketch sets pin 13 as OUTPUT and toggles it HIGH/LOW every 1 second.

```cpp
const int ledPin = 13;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(1000);
}
