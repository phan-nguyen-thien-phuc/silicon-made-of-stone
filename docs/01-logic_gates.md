# 01. Logic Gates

It can be confusing for seasoned learners that we begin learning Computer Architecture with logic gates, but please trust me because it won't go wrong :)

This first part is a bit more about Boolean algebra rather than computers, but is a great way to get the hang of the computer architecture.

According to Wikipedia, a logic gate is a device that performs a Boolean function, a logical operation performed on one or more binary inputs that produces a single binary output.

Basically, they are gates that things can go through, and the things going through are binary units consisting of 1s and 0s, which accordingly may represent the values True and False, hence the word "logic".

In Minecraft, I will use levers to represent binary units since they can either be fully on (1) or fully off (0).

And to see the outcome of the logical operation of the gate I will use lamps, and lamp on will represent 1, lamp off will represent 0.

I also made video captures of the logic gates in action inside Minecraft, which will provide you visual feedback on their functionalities

### 01.1. Buffer gate aka no logic gate

<img width="635" height="262" alt="no logic gate" src="https://github.com/user-attachments/assets/9b9bf48e-15df-4f05-a5ce-2ef1dc41c774" />

This would be, in my opinion, the most straightforward way to represent the buffer gate, or basically no gate at all, the input value is the output value.

This also is the first of the two common single-input gates, meaning it only requires 1 input.

To represent the buffer gate, use the following distinct shape:

<img width="115" height="66" alt="buffer gate shape" src="https://github.com/user-attachments/assets/828f844d-f703-459c-9e8e-62e0c9b63495" />

Truth table:

| A | A |
|---|---|
| 0 | 0 |
| 1 | 1 |

### 01.2. NOT gate

<img width="674" height="294" alt="not gate" src="https://github.com/user-attachments/assets/6eaf7b71-346f-4053-8ee4-20f03f4290c9" />

This is the second of the two common single-input gates, it is also referred to as the inverter, because it inverts the value of the input.

The build for the NOT gate is possible thanks to a property of redstone torches inside Minecraft (non-players would be super confused from this), namely a redstone torch switches off because the block attached to it is powered.

<img width="715" height="708" alt="torch on" src="https://github.com/user-attachments/assets/435ca01e-9c2f-4fe6-9d20-fe7e05f3b190" /><img width="704" height="670" alt="torch off" src="https://github.com/user-attachments/assets/70f5e6cb-ad18-4d4d-956d-6be6fdfe09c4" />

Thanks to this property, logic gates and clocks and even data storage are possible inside the game.

Truth table:

| A | NOT A |
|---|---|
| 0 | 1 |
| 1 | 0 |
