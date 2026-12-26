# 04. Number Systems and Binary Arithmetic

Hello tech heads! Welcome back to a new doc!

In this doc we will discuss about number systems and binary arithmetic, with our main focus on the binary arithmetic side, specifically adders!

This will just gonna be a chill doc and also quite easy to follow! So let's get started!

### 04.1. Number Systems in 5 minutes

This part will not be super crucial but it is still useful to grasp!

To explain a number system, it is just about its **base**, meaning how many **distinct digits** you have before you have to *carry* to the next place. Remember the word *carry* as it won't be the last time you see it :)

| System | Base | Distinct digits | Place values (right to left) |
|---|---|---|---|
| Decimal | 10 | 0 -> 9 | 1, 10, 100, 1000, 10000...|
| Binary | 2 | 0, 1 | 1, 2, 4, 8, 16... |
| Octal | 8 | 0 -> 7 | 1, 8, 64... |
| Hexadecimal | 16 | 0 -> 9, A -> F | 1, 16, 256... |

To convert **binary to decimal**, add together the place values where it is 1:

10111<sub>2</sub> = 16 + 0 + 4 + 2 + 1 = 23<sub>10</sub>

1010<sub>2</sub> = 8 + 0 + 2 + 0 = 10<sub>10</sub>

To convert **decimal to binary** there are 2 ways:
- Repeatedly subtract the biggest powers of 2 that fits (each power of 2 only be subtracted **once**).
- Divide the number repeatedly by 2 and read the **remainders** from **bottom to top** (only take the integer part for every division).

Octal and hexadecimal are shorthands of binary because 2<sup>3</sup> = 8 and 2<sup>4</sup> = 16, so 3 binary bits make up 1 octal digit and 4 binary bits make up 1 hexadecimal digit.

So to convert **binary to octal and hexadecimal**, just group the bits into groups of 3 to convert to octal, and groups of 4 to convert to hexadecimal. And to convert **octal to binary**, convert every digit from left to right to its 3-bit binary version and put them together in the same order, you also do the same when converting **hexadecimal to binary**, but do the 4-bit binary version instead. 

010 100<sub>2</sub> = 24<sub>8</sub>, 567<sub>8</sub> = 101 110 111<sub>2</sub>

1001 1010<sub>2</sub> = 9A<sub>16</sub>, 1A2B0<sub>16</sub> = 0001 1010 0010 1011 0000<sub>2</sub>

To convert **decimal to octal and hexadecimal**, convert decimal to binary first then binary to octal or hexadecimal, and vice versa.

Binary is also the language that every electronics device "speaks" as their processors or controllers are made up of digital wires and switches, which are only either ON or OFF, HIGH or LOW, True or False, 1 or 0... That is one bit, which fits perfect with redstone levers and lamps in Minecraft!

<img width="815" height="429" alt="image" src="https://github.com/user-attachments/assets/63410665-9ee4-4060-9cb1-4f6393de930b" />

Before we move on here are some quick spontaneous redstone lamp representations of binary numbers:

<img width="1355" height="552" alt="image" src="https://github.com/user-attachments/assets/4efb5c07-e65c-46ae-b837-ca4088c365bb" />

So now let's get started with the real business!

### 04.2. Binary Addition

Remember how you learned addition in primary school? Let's do 17 + 9. You would go from right to left, doing 7 + 9 first. 7 + 9 = 16, so you write down 6 and have to carry 1 to the next place, then 1 (from 17) + 1 (carried) = 2. So 17 + 9 = 26.

Binary addition is the same as decimal addition that we all know, but you carry at 2 instead of at 10.

| A | B | A + B | Sum digit | Carry |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 10 | 0 | 1 |

Every addition column produces a **sum bit** and a **carry bit**, and oh do you notice the pattern there with the sum and carry digit?
