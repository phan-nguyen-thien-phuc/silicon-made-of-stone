# 02. Latches and Flip-Flops (Giving Redstone a Memory)

In the first doc, we built the basic logic gates. They were great, except for one tiny problem: **they have the memory of a goldfish.** Flip the input levers off, and the output immediately vanishes. That kind of circuitry is called **combinational logic** - the output *only* depends on the current inputs.

To build anything resembling a real computer (registers, counters, RAM), we need **sequential logic**. The secret ingredient is surprisingly simple: **feedback**. Instead of signals just flowing straight from left to right, we loop the output *back* into the input. That tiny loop allows a circuit to trap a 1 or a 0 and hold onto it, even after we stop touching the levers.

#### Note to Self
Honestly, coming from textbook theory, seeing all the different latch and flip-flop types wired up in 3D space looks way more confusing than it did on paper. So in this doc, we won't try to build every single exotic variation - just the core building blocks that actually matter for computer architecture: the **SR Latch**, the **D Latch**, and the **D Flip-Flop** (plus maybe a **T Flip-Flop** if my brain survives).

### 02.1. SR Latch

This latch is known to be the simplest latch of all, but don't take my word for it as I didn't say it :)

In the "SR", S means Set and R means Reset, and they will be the inputs of our SR Latch.

Its output will be Q (Q is like a universal letter in digital circuits used as the output, so we may see it quite regularly going on) and Q' (pronounced either "Q bar" when written with an overhead line, or "Q prime" when written with an apostrophe). Q and Q' are ***always*** the opposite of each other, so when Q = 1 (aka True) then it must be Q' = 0 (aka False) and vice versa.

Let's see its behavior through its truth table, maybe we can get some clearance:

| S | R | *Bonus: What happens* | Q | Q' |
|---|---|---|---|---|
| 0 | 0 | Nothing is switched, **it remembers** | stays the same | stays the same |
| 1 | 0 | Set mode | 1 | 0 |
| 0 | 1 | Reset mode | 0 | 1 |
| 1 | 1 | Both pressed at once, **invalid** | invalid | invalid |

<img width="250" height="142" alt="hold up" src="https://github.com/user-attachments/assets/1590045c-c9a1-4c94-8c5e-3dc6223f883e" />

Hold up, hold up. What do you mean ***invalid***?

Yes it is confusing, but let's back up a few steps first to find the problem.

The SR Latch can be built with either 2 NAND gates or 2 NOR gates that listen to the others' output. I would recommend using the NOR gates because we are working in Minecraft and NOR gates are simpler to build, in my opinion :)

<img width="257" height="214" alt="image" src="https://github.com/user-attachments/assets/b60d7ca1-e63e-4f7e-b4db-b407c0b460a1" />

*(Please note: At the point where the 2 red lines seem to intersect, they actually cross over/under each other)*

At this point, implementing it straight into Minecraft is not really a problem anymore, as we have already covered the NOR gates and even roasted the NOT gate twice in a row in the last doc :)

Let's see my implementation inside Minecraft and also its states too.

<img width="921" height="570" alt="set on" src="https://github.com/user-attachments/assets/03e91f7f-e23e-4a91-ae5b-33d08a201d34" />

Okay here is my implementation. As you can see, the bottom lever aka Set is switched ON while the top lever aka Reset is switched OFF (S = 1, R = 0). In this case, lamp Q is switched ON (Q = 1) and lamp Q' is OFF (Q' = 0).

<img width="903" height="569" alt="image" src="https://github.com/user-attachments/assets/09a732b2-e447-40d8-b82c-d0d87c5abb33" />

And in this case, the Set lever is at OFF and the Reset lever is at ON (S = 0, R = 1), switching lamp Q off and lamp Q' on (Q = 0, Q' = 1).

<img width="928" height="570" alt="s0r0 after s1r0" src="https://github.com/user-attachments/assets/4c3fe397-45c2-48c3-9507-7537988af237" />

This here is the case right after when S = 1 and R = 0, and I switch S to 0, making S = 0 and R = 0. And as you can see, it remembers the previous state. ***Keyword: remember***. Which would make the following case also S = 0 and R = 0 but its previous state is S = 0 and R = 1.

<img width="921" height="568" alt="s0r0 after s0r1" src="https://github.com/user-attachments/assets/440edcb3-51f9-4a1f-9ede-2f82a0ff4b0b" />

Okay we have taken a fair number of steps back :) So now let's address the elephant in the room!

So let's see what will happen when we switch both S and R to 1:

<img width="904" height="569" alt="image" src="https://github.com/user-attachments/assets/4fa2106b-4ab5-4570-a430-22f86706f25a" />

So Q and Q' are just switched off. What is the bad thing about it?

Remember how I ***emphasized*** that Q and Q' are ***always*** the opposite of each other? That is actually a *big chonky MUST* because the apostrophe on the Q by definition means opposite in all cases. But here Q = 0 and Q' = 0, so the important rule is broken.

At the core of the logic, a NOR gate will output a 1 only when all (in this case, both) of its inputs are 0, so when S and R are both at 1, their according NOR gates output 0, switching the Q and Q' lamps off.

The thing making the S = 1 R = 1 case invalid is when S and R are switched to 0 **at the same time**. Here they shut each other off and on again, making the redstone torches flicker off and on too much and burn out. Let's see it in action.

<img width="500" height="281" alt="2026-12-2023-55-18-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/ca7c74cb-e79c-4ec1-82c6-f447743ecf1d" />

Here in the GIF ( sorry for the jitteriness since embedding an MP4 here is not allowed :( ), it is evident that after I swapped out the 2 levers with redstone dusts and a single uniform lever, and switching it on and then off to mimic the "switching off at the same time" action, the redstone torches and lamps pulse like a disco party :)

The pulsing is because I used repeaters to amplify the redstone current since the criss-cross applesauce paths of the redstone dusts exceeds 15, which would also explain the slight delay when switching on either S or R after the S = 0 R = 0 state if you implement this EXACT build of the SR latch, and to exit that pulsing loop you have to break away one redstone dust in the loop and it will simply stop. Without the repeaters, mening when the redstone reaches by itself, there would be no delay, resulting in a torch burnout.

The real problem IRL is that when that happens, it can't decide whether to switch Q or Q' on, making the output unpredictable and unreliable.

That was a crazy ride with the simplest latch :) I hope that you survived through the first obstacle of this doc because more awaits!

### 02.2. Gated SR Latch

*I have actually written this entire section so well but then had some problems making the whole thing deleted so I am kinda rewriting this in agony and despair >:( but now it is the chance for me to fine-tune the section.*

Since we fought through the SR Latch already, this - I assure you - will not be a problem :)

In the gated SR Latch, there will be a gate (duh), more often referred to as enable or clock, represented by the letter E. When E = 0, the gate is closed and the latch ignores S and R completely. And when E = 1, the gate opens and the latch works like normal.

With this logic in mind, let's pull up the truth table:

| E | S | R | *Bonus: What happens* | Q | Q' |
|---|---|---|---|---|---|
| 0 | X | X | SR inputs are ignored, **it remembers** | stays the same | stays the same |
| 1 | 0 | 0 | Nothing is switched, **it remembers** | stays the same | stays the same |
| 1 | 1 | 0 | Set mode | 1 | 0 |
| 1 | 0 | 1 | Reset mode | 0 | 1 |
| 1 | 1 | 1 | Both pressed at once, **invalid** | invalid | invalid |

( X means "doesn't matter", aka there can either be 1 or 0, not at the same time though :) )

To implement this, we can call our friend AND gate to the game and stick 2 of it on to the plain SR Latch, like so:

<img width="420" height="260" alt="image" src="https://github.com/user-attachments/assets/1f2e932f-47c9-40a7-8c66-626cc42ee163" />

When E = 0 the latch sees S2 and R2 are both 0 and it just remembers, but when E = 1 the AND gates pass the S and R values straight to S2 and R2 and into the latch. But why does it work?

Let's pull up the AND gate, but this time we hook up the AND gate with a known value (0 and 1) and an unknown input:
- 0 AND A = 0
- 1 AND A = A

The AND gate requires all inputs to be 1 to output 1. So in the first instance we already established it to be 0, therefore it can just simply output 0 because it cannot output 1 from the known 0. But in the second instance, it can't simply output a 1 because it needs to know the value of A.
- If A = 0, 1 AND A = 1 AND 0 = 0
- If A = 1, 1 AND A = 1 AND 1 = 1

The output happens to be the exact value A inputs, therefore *passed straight through*. Let's see it in action in Minecraft!!

<img width="972" height="405" alt="image" src="https://github.com/user-attachments/assets/5c091484-c894-4f8c-884e-6fd2288635fb" />

<img width="450" height="232" alt="2026-12-2112-11-42-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/e623ebb5-624a-4d7c-aa1a-3afe5dab84cf" />

*(Please have some patience for the GIF though hihi)*

I actually reused the SR Latch from last section and plugged in 2 AND gates at R and S, simple as that :)

So why is this even necessary? In the plain SR Latch, any change in S or R will change the memory right away, IRL just a slight wiggle in signal can make this happen. With the gate, changes are only allowed when the gate is opened. This can be seen as the ancestor of clocked circuits, where a bunch of latches are updated thanks to a signal act as an E gate, and E can open and close cyclically, hence the name "clock". It is also the stepping stone of the D Latch, which we will talk about right now :)

### 02.3. D Latch

The D Latch can be seen as the upgrade of the gated SR Latch.
- D (Data) is the only switch you need, being "the data you want to store".
- E (Enable) is still the gate.

The logic behind this bad boi is that when E = 1 the gate is open and the output Q can simply copy the input D, and when E = 0 then the output Q *freezes* at whatever state it was at, no matter how D changes.

Therefore we have the D Latch's truth table:

| E | D | *What happens* | Q | Q' |
|---|---|---|---|---|
| 0 | X | gate is closed, **it remembers** | stays the same | stays the same |
| 1 | 0 | *copies value 0 from D* | 0 | 1 |
| 1 | 1 | *copies value 1 from D* | 1 | 0 |

Wait... The upgrade went so hard that the invalid case got yeeted into Tobey's Spiderman's universe !?!? (get the reference? haha)

Jokes aside, yes. The D Latch manages to avoid the invalid case by establishing the relationships between the input D and the S and R inputs from the gated SR Latch as such: S = D, R = NOT D.

This approach takes advantage of the core idea that S and R must carry different values, totally avoiding the S = 1 R = 1 case that we mentioned earlier in the first section but it also avoids the S = 0 R = 0 case aka the *remember* case. This however, wouldn't be a problem anymore as switching E to 0 recreates the S = 0 R = 0 case.

So let's get creative in Minecraft since we know how to build it already! But first, for the non-gamer nerds:

<img width="452" height="257" alt="image" src="https://github.com/user-attachments/assets/a168ebf1-9ee9-47e5-9a54-f076715c82e9" />

Now we see my implementation in Minecraft:

<img width="1116" height="528" alt="image" src="https://github.com/user-attachments/assets/56777c93-2001-4d53-94d1-e3473ac616ab" />

Here I once again reused the gated SR Latch from before, hooked up D and NOT D to the two AND gates of S and R accordingly, and also made two long lines of redstone to see the output better without too much moving and flying :) Let's see it in action through the GIF since GitHub doesn't allow MP4 embeddings :)

<img width="450" height="233" alt="2026-12-2120-41-46-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/e6642b19-b620-4865-89a0-9c3b302774cb" />

In the demo, you can see a massive delay of the Q and Q' lamps after I switch the D lever when E is enabled. That is actually because I used repeaters to amplify the redstone along the long redstone dust paths because of the 15-block limit. IRL the changes happen immediately with very subtle or zero delay. That's also why the D Latch is also referred to as the transparent latch because the output Q transparently copies *exactly* the data input D when the gate is open, but I doubt that anyone calls it the transparent latch outside professors and instructors and courses and textbooks :)

The D Latch we talked about is the high-level-activated D Latch, meaning Q copies D when E = 1. The low-level-activated D Latch also certainly exists as therefore Q copies D when E = 0. To implement this you can just plug in a NOT gate at E before the two AND gates, you know the drill by now!

### 02.4. Gated D Latch

This feels more or less like a late April Fool's joke but is a great way to learn the fact that it is not always the case that the meaning changes when you plug in another word because the gated D Latch is... the D latch :)

<img width="607" height="682" alt="image" src="https://github.com/user-attachments/assets/aa10c8b3-9866-456a-ae83-5fb575186367" />

The word "gated" is redundant for the D Latch because it basically represents the input E aka the gate, which is a crucial element making up the D Latch. The "gated" part is already inside the D Latch. If there is anyone who still says "Gated D Latch", it is because they want to emphasize that the D Latch derives from the gated SR Latch.

However, a D Latch without the gate is not a D Latch anymore, because by then Q would just be blatantly copying D nonstop, in which it is just an overengineered piece of copper wire. So when people say D Latch, they 100% mean the one with the Enable gate.

Now let's move on to the brother from other parents of the D Latch, but hold on, if you have been reading along and building in Minecraft nonstop to this point, I insist doing a lap around your room or - even better - to the kitchen and grabbing some water!

Okay, on we go!

### 02.5. D Flip-flop

As we have previously learned that in the D Latch, the output Q exactly copies the data input D when the gate is open, and only freezes when the gate is closed. The D Latch kinda resembles the live stream camera, capturing every moment when the streamer hits stream and freezes when they hit pause. The D Flip-flop functions more like a camera that takes a photo right when you hit the shutter.
- D (Data) still remains as the data input.
- CLK (Clock) now replaces E.

The output Q copies D only exactly at the instant when the CLK goes from 0 to 1 (often referred to as rising-edge), else Q just stays as it was, ignoring D fully.

So with the logic of the D Flip-flop in mind, we can now craft up its truth table:

| CLK | D | Q (next) | Q' |
|---|---|---|---|
| 0 -> 1 | 0 | 0 | 1 |
| 0 -> 1 | 1 | 1 | 0 |
| else | X | stays the same | stays the same |

The D Flip-flop is by far the hardest and the most daunting to implement inside Minecraft because of its sheer complexity, or it is probably because I implemented the conventional master-slave ( yes I know it sounds so much like a fetish :) ) D Flip-flop circuit which basically contains 2 D Latches inside it. To implement it from scratch (because I had to do so), I had to start with one SR Latch, then add in a gate to make it a gated SR Latch, then turn the S and R inputs into a single D input to get the D Latch, and repeat the same process, and then add in two NOT gates for the CLK's path. But that's not all because I had to tune the timing and delay of the redstone with repeaters to make everything work correctly. ***YES THAT WAS VERY DAUNTING BUT IT ACTUALLY WORKED!!*** So let me show you the logic diagram of the D Flip-Flop:

<img width="622" height="202" alt="image" src="https://github.com/user-attachments/assets/568c19d0-c122-46ea-a278-73c12645b94f" />

Source: https://www.build-electronic-circuits.com/wp-content/uploads/2022/11/Dflipflop-Master-Slave-edge-triggered-latches-768x257.webp

And so here is the final build!

<img width="1649" height="330" alt="image" src="https://github.com/user-attachments/assets/465dcaad-c667-4fcf-b1d7-92ec2da97cf8" />

That is definitely confusing at first glance, so now we see it in action:

<img width="450" height="233" alt="2026-12-2123-26-57-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/028bbea2-d0d7-4032-be38-16cc1f2fb1d7" />

Super sorry because it looked like I recorded with a mashed potato. Anyways, the left lever is D, right lever is CLK, and the left lamp afar is Q, right lamp afar is Q'.

As you can see, when initially D = 0 CLK = 0 Q = 0 Q' = 1, I flipped D to 1 without flipping CLK to 1 yet and the outputs remained, but when I flip CLK to 1 the output became Q = 1 Q' = 0. After that, flipping the D lever as much as possible doesn't change the output, only when the CLK is switched off and then switched back on does the output possibly change right at the moment CLK is switched back on.

My build has a lot of delays because it is a long build both lengthwise and timewise :) so redstone power runs out fairly easily, forcing me to use repeaters which cause the delays.

The D Flip-flop we discussed is called a rising-edge-activated D Flip-flop because the output Q only copies the input D's value at the edge where the CLK goes *up* from 0 to 1. There is also a falling-edge-activated D Flip-flop, in which the output Q only copies the input D's value at the edge where the CLK goes *down* from 1 to 0.

There will surely be a different way to build the D Flip-flop by using different logic gates, but I wouldn't go too far into them as we still have a lot of topics left to cover and I still need my sanity :)

And now we move on to the last monster of the topic...

### 02.6. T Flip-flop

Because we have covered the D Flip-flop already, building the T Flip-flop won't be a problem, but grasping its logic can be a bit confusing. So hang tight :)

Toggling (from the T in the name) means changing between 2 states. If the current state is 0 or OFF, toggling would switch the current state to 1 or ON, and vice versa.

The T Flip-flop would require 2 inputs:
- T (Toggle) would decide if the next clock ticks do anything.
- CLK remains, so changes still only happen at the rising edge.

The logic behind the T Flip-flop is: if T is switched to ON then the rising edge from the CLK **toggles** the output value Q, but if T is switched to OFF then the output Q remains the same.

Therefore with the logic in mind, we can craft up the truth table:

| CLK | T | old Q | new Q | *What happens* |
|---|---|---|---|---|
| 0 -> 1 | 0 | Q | Q | T is OFF so the clock rises don't count |
| 0 -> 1 | 1 | 0 | 1 | T is ON so the clock rises count |
| 0 -> 1 | 1 | 1 | 0 | T is ON so the clock rises count |
| else | X | Q | Q | No rising edge so no change |

If you have been really following me through this doc then that's great, because if you just randomly want to start from right here then it would hit you like a brick because the build is really complex. But I would assume that you have successfully built the D Flip-flop, so the T Flip-flop is now just a walk in the park :)

To implement it, you take the D Flip-flop and hook its output Q to an XOR gate with the input T, the gate's output will be the D that you will feed into the D Flip-flop. Therefore here is my final build!

<img width="1920" height="535" alt="t flip-flop" src="https://github.com/user-attachments/assets/2b591f38-5bdd-4553-b6eb-813b81557647" />

<img width="450" height="232" alt="2026-12-2220-25-36-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/27971679-b12e-4210-8674-50cbfdbca951" />

Luckily this is recorded when it is night inside Minecraft so the output lamps are still visible :)

In the GIF you can see the logic of the T Flip-flop in action. When T = 0 then any CLK switch doesn't change the state of the output Q, but when T = 1 then any rising edge of the CLK **toggles** Q.

Similar to the D Flip-flop that we talked about, the T Flip-flop we just covered is the rising-edge-activated T Flip-flop, meaning that Q is toggled when T = 1 and CLK goes from 0 to 1. And there is also a falling-edge-activated T Flip-flop, you know the drill :)

---

## Wrapping Up

And that's a wrap on memory! We went all the way from a raw **SR Latch** with its disco party pulsing to the **Gated SR Latch**, **D Latch**, the **Master-Slave D Flip-Flop**, and finally the **T Flip-Flop** - giving our redstone circuits actual state, gating, edge-triggered timing, and toggling.

### What's Next?
After tuning repeater delays and feedback loops and agonizing rewriting, I suggest we all taking a little breather. Therefore, in **Doc 03**, we're taking a relaxing detour back to combinational logic: rebuilding the basic gates from Doc 01 using **only NAND gates** and **only NOR gates** (the so-called universal gates). Same Boolean algebra, way less timing chaos.

See you in the next doc!
