# Number Addition Tutorial (For Kids)

This tutorial will show you how to use your ChikoBot to add two numbers together using the Serial Monitor. It's super easy and fun!

---

## What You Need
- Your ChikoBot
- A computer with Arduino IDE or PlatformIO
- A USB cable

---

## What Does This Program Do?
This program helps you add two numbers together! You type a number on your computer, press Enter, then type another number and press Enter again. The computer will tell you the answer!

---

## How To Use It
1. **Upload the code to your board.**
2. **Open the Serial Monitor** .
3. **Set the baud rate to 115200** (bottom right of the Serial Monitor window).
4. **Follow the instructions:**
   - Type your first number and press Enter.
   - Type your second number and press Enter.
   - The answer will appear!
   - You can keep adding more numbers as many times as you want.

---

## The Code (Explained)

```cpp
#include <Arduino.h>

// --- Description for Kids ---
// This program helps you add two numbers together!
// You type a number on the computer, press Enter,
// then type another number and press Enter again.
// The computer will tell you the answer!

void setup() {
	Serial.begin(115200); // Start talking to the computer
	Serial.println("Type first number and press Enter:"); // Ask for the first number
}

void loop() {
	static int step = 0; // 0 means waiting for first number, 1 means waiting for second number
	static int number1 = 0; // This will hold the first number
	static int number2 = 0; // This will hold the second number

	// Check if you typed something
	if (Serial.available()) {
		String input = Serial.readStringUntil('\n'); // Read what you typed
		input.trim(); // Take away any spaces
		if (input.length() == 0) return; // If you didn't type anything, do nothing

		if (step == 0) {
			number1 = input.toInt(); // Save the first number
			Serial.println("Type second number and press Enter:"); // Ask for the second number
			step = 1; // Now wait for the second number
		} else if (step == 1) {
			number2 = input.toInt(); // Save the second number
			int sum = number1 + number2; // Add the two numbers
			Serial.print("The answer is: "); // Tell the answer
			Serial.println(sum);
			Serial.println("Type first number and press Enter:"); // Start again
			step = 0; // Go back to waiting for the first number
		}
	}
}
```

---

## What Happens?
- The board will ask you to type the first number.
- After you type it and press Enter, it will ask for the second number.
- When you type the second number and press Enter, it will show you the answer!
- You can keep playing and adding numbers as much as you want.

---

## Try Changing It!
- Can you make it multiply instead of add?
- Can you make it say something funny if the answer is 10?

Have fun coding! 🚀
