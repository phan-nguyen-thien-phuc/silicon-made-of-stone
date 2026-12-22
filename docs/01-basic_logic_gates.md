# 01. Basic Logic Gates

It can be confusing for seasoned learners that we begin learning Computer Architecture with logic gates, but please trust me because it won't go wrong :)

This first part is a bit more about Boolean algebra rather than computers, but is a great way to get the hang of the computer architecture.

According to Wikipedia, a logic gate is a device that performs a Boolean function, a logical operation performed on one or more binary inputs that produces a single binary output.

Basically, they are gates that things can go through, and the things going through are binary units consisting of 1s and 0s, which accordingly may represent the values True and False, hence the word "logic".

In Minecraft, I will use levers and lamps right beneath to represent binary units since they can either be fully on (1) or fully off (0).

And to see the outcome of the logical operation of the gate I will use lamps, and lamp on will represent 1, lamp off will represent 0.

I also made video captures of the logic gates in action inside Minecraft, which will provide you visual feedback on their functionalities

### 01.1. Buffer gate or no logic gate

<img width="1559" height="347" alt="no logic gate" src="https://github.com/user-attachments/assets/9be2fc96-5364-4ca0-b8df-38f56d2c7832" />

This would be, in my opinion, the most straightforward way to represent the buffer gate, or the "no gate" gate, the input value is the output value.

To represent the buffer gate, use the following distinct shape:

<img width="115" height="66" alt="buffer gate shape" src="https://github.com/user-attachments/assets/828f844d-f703-459c-9e8e-62e0c9b63495" />

The logic is simple, but the use case is very hard to grasp when just starting, so I recommend taking it easy first and therefore just use the "no gate" for now. I will hopefully cover the buffer gate again in a different topic :)

Truth table:

| A | A |
|---|---|
| 0 | 0 |
| 1 | 1 |

### 01.2. NOT gate

<img width="1311" height="285" alt="not gate" src="https://github.com/user-attachments/assets/8513c53c-7537-4069-a75b-1fe5a4050b34" />

This is the second of the two common single-input gates and also first of the three "pillars" of logic gates, it is also referred to as the inverter, because it inverts the value of the input.

The build for the NOT gate is possible thanks to a property of redstone torches inside Minecraft (non-players would be super confused from this), namely a redstone torch switches off because the block attached to it is powered.

<img width="728" height="354" alt="torch on torch off" src="https://github.com/user-attachments/assets/91ad40b7-5317-4c78-ab72-499d161130bb" />

Thanks to this property, logic gates and clocks and even data storage are possible inside the game. However, it won't work on the non-conductive blocks (glass, slabs, stairs, fences, walls, hoppers...) as the attached block, I used iron blocks in the gate so it worked.

To represent the NOT gate, use the following distinct shape:

<img width="112" height="62" alt="not gate shape" src="https://github.com/user-attachments/assets/4ef4c204-08cc-4a59-87cc-5ff20e679a02" />

Truth table:

| A | NOT A |
|---|---|
| 0 | 1 |
| 1 | 0 |

### 01.3. AND gate

<img width="1249" height="690" alt="and gate" src="https://github.com/user-attachments/assets/b6a49406-fee8-483e-b414-563bf295b5fd" />

This is the second of the three "pillars" of logic gates, it however needs two or more inputs.

Only when all inputs have the value True (or 1) does the output have the value True, else the output would be False.

Each lever inverts the redstone torch on top of its iron block, and both torches feed into the middle redstone dust. As long as either lever is OFF, at least one torch stays lit, which powers the middle dust and keeps the output torch (and lamp) OFF. Only when both levers are ON do both input torches turn off—depowering the middle dust and allowing the output torch to light up the lamp.

That is the mechanism of the AND gate inside Minecraft. There is probably an uncountable number of ways to implement it but I believe this is the best way.

To represent the AND gate, use the following distinct shape:

<img width="117" height="65" alt="and gate shape" src="https://github.com/user-attachments/assets/4ac12435-231d-4c8a-8b0a-6f8485ea32e5" />

Truth table:

| A | B | A AND B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### 01.4. OR gate

<img width="1115" height="664" alt="or gate" src="https://github.com/user-attachments/assets/baba33ce-d609-495f-81e2-1603fb879d93" />

This is the third and the final of the three "pillars" of logic gates and also needs 2+ inputs.

This gate can be seen as lenient because at least one of the inputs has to have the value True for the gate to return True.

The build for this gate is much simpler compared to its friend AND gate :) since hooking up 2 levers with the same redstone flow of the lamp is enough.

I used the repeaters to prevent the lamp under the lever being activated by the other lever, and I just used them for all multiple-input gates for the uniformity. Repeaters can function like diodes, they restrict redstone flow to only one way, but they can also used to amplify the redstone current. We will cover that in a different topic, hopefully :)

To represent the OR gate, use the following distinct shape:

<img width="117" height="57" alt="or gate shape" src="https://github.com/user-attachments/assets/af86104d-bfea-46bf-8b3e-d79340e2364f" />

Truth table:

| A | B | A OR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

The three gates NOT, AND, OR are considered the "pillars" of logic gates because literally every logic gate that you can imagine of can be made with these three gates, but for now we don't go too far yet, because the name of this doc is "Basic Logic Gates" :)

So let's get to see the hybrids!

### 01.5. NAND gate

<img width="1738" height="799" alt="nand gate" src="https://github.com/user-attachments/assets/5efd525f-658d-433f-8614-7814bed628e1" />

<img width="606" height="408" alt="nand meme" src="https://github.com/user-attachments/assets/c05b19d1-ae87-42c2-86ff-8e54ed5f52d8" />

Yes this is the best way to explain how the NAND gate works, nothing more nothing less :)

To build it, I hooked up a NOT gate right after an AND gate and TAH-DAH :)

To represent the NAND gate, use the following distinct shape:

<img width="117" height="57" alt="nand gate shape" src="https://github.com/user-attachments/assets/f96a8ef2-be28-403c-9374-b0339438a6ce" />

Truth table:

| A | B | A NAND B |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

The truth table amplified the fact that NAND gate is just getting the output from the AND gate and running it through the NOT gate.

### 01.6. NOR gate

<img width="1406" height="585" alt="nor gate" src="https://github.com/user-attachments/assets/fe7a2269-7b78-4723-a7fe-77ded5012f14" />

<img width="569" height="534" alt="nor meme" src="https://github.com/user-attachments/assets/cce50b32-ce34-4d01-ac7d-bfd369e94956" />

NOT gate is living a double life at this point :)

And to build it, I also hooked up a NOT gate right after an OR gate, literally the same approach as the NAND gate.

To represent the NOR gate, use the following distinct shape:

<img width="119" height="57" alt="nor gate shape" src="https://github.com/user-attachments/assets/6b22f921-9cab-42e6-92f7-2abc182dbb43" />

Truth table:

| A | B | A NOR B |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

### 01.7. XOR gate

<img width="1235" height="783" alt="xor gate" src="https://github.com/user-attachments/assets/8bb830c0-ce8e-448a-b7d7-7371c4fa6db9" />

This is the final basic logic gate that we will be talking about in this doc.

The XOR (exclusive OR) gate in the built case gives out the value True ONLY when 1 input has the value True.

The XOR gate can actually have more than 2 inputs, in which it will function as an "odd parity checker", namely it will output True if there is an odd number of inputs have the value True.

The Minecraft build of the XOR gate is quite confusing and I actually built it from DakotaCraft, they also built basic gates and created YouTube Shorts of the builds. Link to their channel: https://www.youtube.com/@DakotaCraft

How it works:
- Both OFF (0, 0): Both input blocks are unpowered, so their torches stay ON. They power the center dust (turning the center torch OFF) and power both upper branches, keeping both output torches—and the lamp—OFF.
- Only one ON (1, 0 or 0, 1): The active lever turns its side torches OFF, depowering that upper branch so its output torch turns ON. Meanwhile, the inactive side keeps the center dust powered (center torch stays OFF), so the lamp turns ON.
- Both ON (1, 1): Both side torches turn OFF, which depowers the center dust. This lets the center torch turn ON, powering both upper branches at once and turning the lamp OFF again.

To represent the XOR gate, use the following distinct shape:

<img width="117" height="55" alt="xor gate shape" src="https://github.com/user-attachments/assets/c8bb9295-afa5-4244-ac23-2884191b4fa2" />

Truth table:

| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

---

## Wrapping Up

And that's a wrap on the basic logic gates! Starting from a single piece of redstone dust acting as a buffer, we now have the three pillars (**NOT**, **AND**, **OR**), their inverted hybrids (**NAND**, **NOR**), and the classic **XOR** gate, plus a healthy amount of redstone torch inversion logic along the way.

*(Note: If you're wondering about **XNOR**, just slap another NOT gate onto the end of XOR, you already know the drill by now haha.)*

### What's Next?
Combinational logic is fun, but right now these circuits have the memory of a goldfish: flip the lever off, and the output is gone. In the next part, we'll finally give our redstone some memory by building **Latches and Flip-Flops**.

See you in the next doc!
