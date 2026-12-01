# 6.3 L12: Radio receiver (teacher setup)

## Before you start

This is the program for the **receiver micro:bit**. It is the one that stays plugged into your computer.

It listens for the pressure readings sent by the sensor micro:bit and passes them to the computer, so the class can watch a live graph.

The next steps explain each part of the program. The last step downloads it and shows you where to find the graph. You do not need to change any code.

## On start

``||basic:on start||`` runs once, when the micro:bit turns on.

* It stores the radio group number, 12, in a variable, then uses that variable to set the radio group. This must match the number on the sensor micro:bit.
* It shows a **P** on the display.

#### ~ tutorialhint

```blocks
let radiogroupnumber = 0
radiogroupnumber = 12
radio.setGroup(radiogroupnumber)
basic.showLeds(`
    . # # # .
    . # . # .
    . # # # .
    . # . . .
    . # . . .
    `)
```

## When a reading arrives

``||radio:on radio received||`` runs each time a named value arrives by radio. There is no forever loop in this program. It only acts when it hears something.

* It writes the name and the value to the computer over the USB cable. This is what draws the graph.
* It scrolls the value across the display.

It passes on whatever name and value it receives, so it works unchanged if the sensor micro:bit is set to send a different measurement.

#### ~ tutorialhint

```blocks
radio.onReceivedValue(function (name, value) {
    serial.writeValue(name, value)
    basic.showString("" + value)
})
```

## Button B

Pressing **B** shows the radio group number.

If the two micro:bits do not seem to be communicating, press **B** on each one and check that both show the same number.

#### ~ tutorialhint

```blocks
let radiogroupnumber = 0
input.onButtonPressed(Button.B, function () {
    basic.showString("" + radiogroupnumber)
})
```

## Plug in the micro:bit

Plug the micro:bit into your computer with the USB cable. If the micro:bit is already in a Breakout Board, make sure the Breakout Board is turned on.

<img src="https://raw.githubusercontent.com/Forward-Education/pxt-fwd-tutorials/main/fwd/smart-solar/curriculum/general-assets/pluganim.webp" alt="Plug micro:bit into USB port on computer" style="display: block; width: 40%; margin:auto;">

## Pair the micro:bit

Click the three dots beside the ``|Download|`` button, then click on _Connect Device_.
Next, follow the steps to pair your micro:bit.

<img src="https://raw.githubusercontent.com/Forward-Education/pxt-fwd-tutorials/main/fwd/smart-solar/curriculum/general-assets/pairmicrobitGIF.webp"  alt="Pairing gif" style="display: block; width: 60%; margin:auto;">

## Download and show the graph

1. Select ``|Download|`` to download the code to the micro:bit.
2. Leave this micro:bit plugged in and connected.
3. Turn on the sensor micro:bit. When readings start to arrive, ``|Show data Device|`` appears under the simulator. Select it to see the graph.

For the demonstration in class, open this tutorial again on the computer the receiver is plugged into, so the graph is ready to show.

```template
// Receiver plugged into the computer: graphs the pressure in Show data and scrolls it. B = show the radio group.
// Kept as OpenSciEd wrote it.
input.onButtonPressed(Button.B, function () {
    basic.showString("" + radiogroupnumber)
})
radio.onReceivedValue(function (name, value) {
    serial.writeValue(name, value)
    basic.showString("" + value)
})
let radiogroupnumber = 0
radiogroupnumber = 12
radio.setGroup(radiogroupnumber)
basic.showLeds(`
    . # # # .
    . # . # .
    . # # # .
    . # . . .
    . # . . .
    `)
```

```package
radio=radio
```
