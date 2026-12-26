# Stranger Things Wall

*Typed messages, spelled out one light at a time.*

**Written by:** MD Kazi Jawadul Islam  
**Category:** Embedded Systems · 2 min read

Inspired by the light wall in the series *Stranger Things*, this project turns text typed on a computer into a sequence of lit letters with sound.

## 1. Spelling a message

Each of 26 LEDs stands for a letter from A to Z. A word sent through the serial monitor is spelled out in order, with a different buzzer pitch for each letter and a pause for spaces.

## 2. Five special modes

- **01, Demogorgon:** fast strobe with screeching tones.
- **02, Upside Down:** random letters with low growls and uneven pauses.
- **03, Run:** a quick chase from A to Z and back.
- **04, Christmas:** alternating blink patterns.
- **05, Mind Flayer:** a heartbeat-style pulse.

## 3. The hardware

An Arduino Nano drives four 74HC595 shift registers, controlling many LEDs with only three pins. A piezo buzzer provides the sound.

## 4. How the code is organized

Serial input is checked for a command; anything else is treated as a message. Each mode has its own function, and shared helpers light one letter or set all outputs.

## 5. Possible next steps

Wireless input from a phone, adjustable speed, and non-blocking timing so a running effect can be interrupted.
