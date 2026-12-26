# 03. Boolean Algebra and The Universal Gates

We see each other again, enthusiasts!

As we were already through with the memory nightmare, this will be a bit of detour for us all to enjoy! Therefore the topic discussed today will be Boolean Algebra and the universal gates, and I am actually very sure that you already know what the universal gates are but I am just going to hold onto it for now hehe.

To be honest, Boolean Algebra is actually my favorite branch of Mathematics, but it is a fairly big field as it is not only tied to True and False and AND OR NOT. So even though I can yap a lot about it, I would only cover the sufficient material here so as not to overwhelm you and even me :)

So let's get started!

### 03.1. Boolean Algebra in 5 minutes

Remember the three pillars of logic gates aka the NOT, AND and OR gates? They actually represent three operations which are the foundations of literally every logic operation you can imagine of.

| Operation | *can also be referred to as* | Symbol | Meaning |
|---|---|---|---|
| NOT | negation | ¬A or A' | the value is flipped |
| AND | Boolean multiplication | A·B | gives 1 only if both are 1 |
| OR | Boolean addition | A+B | gives 1 if at least one is 1 |

Now we come to a set of rules and they are weird words, but please keep in mind that it is better to know how the rule works without knowing its name than to know the rule's name without knowing how it works.

| Rule | AND form | OR form |
|---|---|---|
| Identity | A·1 = A | A+0 = A |
| Null | A·0 = 0 | A+1 = 1 |
| Idempotent | A·A = A | A+A = A |
| Complement | A·¬A = 0 | A+¬A = 1 |
| Double negation | ¬¬A = A ||
| De Morgan | ¬(A·B) = ¬A+¬B | ¬(A+B) = ¬A·¬B |

Here, De Morgan's laws will be your best friend because with them you can swap an AND gate for an OR gate (plus adding a few double negations) which is actually a power move in the following sections.

### 03.2. The Universal Gates

As you may recall, I roasted the NOT gate because it had been living a double life with the AND gate and the OR gate :) Of course that was only meant as a harmless joke. But now as a form of bringing justice back to the NOT gate, its children - the NAND gate and the NOR gate - are receiving the limelight today!

The NAND gate and NOR gate are universal because with only one of them, you can literally build the NOT, AND and OR gates, and from these three you can build every logic gate possible!

Before we get into this topic's real business, let's head to Minecraft to rebuild the NAND and NOR gates, and I gotta say, after fighting through the latches and flip-flops, coming back to building these logic gates feels like a breeze :)

<img width="627" height="557" alt="nand nor" src="https://github.com/user-attachments/assets/916daa55-1861-4633-ad21-edf5723e73db" />

I also managed to optimize the build of the NAND gate in comparison to the first doc (because the old NAND gate from doc 1 was basically an AND gate back-to-back with a NOT gate, but the AND gate build already contained a "NOT gate ish" redstone torch flip so they practically cancel each other out) so that's pretty cool :) However for the NOR gate I solely believe it has reached its optimization already.

And if you have already forgotten the logic behind the two gates, here is the truth table:

| A | B | Q = NAND(A, B) | Q = NOR(A, B) |
|---|---|---|---|
| 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

Now what we are going to take is to use the NAND gate and the NOR gate to build the NOT gate, then AND gate and OR gate and even the NOR/NAND gate and the XOR gate, but we don't stop there because I will also include the XNOR gate too!

So now let's get crafty!

### 03.3. Everything from NAND

As we have already know, the NAND gate is basically the AND gate and then the NOT gate right after to negate the AND gate's output, therefore we have:

**NAND(A, B) = ¬(A·B)**

And so we build the other gates:

| Gate | Build | *Why it works* | Number of NAND gates |
|---|---|---|---|
| NOT | NAND(A, A) | ¬(A·A) = ¬A | 1 |
| AND | NOT(NAND(A, B)) | ¬¬(A·B) = A·B | 2 |
| OR | NAND(¬A, ¬B) | ¬(¬A·¬B) = A+B (De Morgan) | 3 |
| NOR | NOT(OR(A, B)) | inverts the OR gate | 4 |

The XOR gate and the XNOR gate are kind of beefy so I will cover it right after we see the others built with NAND gates in Minecraft! Oh almost forgot, of course I have to show the logic diagrams first for the theory nerdy brothers and sisters :)

<img width="627" height="417" alt="image" src="https://github.com/user-attachments/assets/67020ddb-fd0e-417e-9d56-4674aa990a26" />

<img width="1127" height="536" alt="image" src="https://github.com/user-attachments/assets/39f707d1-c38d-4f4a-a03c-a9f1b464d18d" />

Okay so the XOR gate, the logic behind it is that it outputs 1 when only one of two inputs is 1 (in our case we are only dealing with one or two inputs per every gate). So mathematically it would be Q = A·¬B + ¬A·B. Let's do some backwards reasoning!

To get A we use A (duh) and to get ¬B we can use NOT(B) or NAND(B, B), so according to the table above we can get A·¬B with AND(A, NAND(B, B)) or NOT(NAND(A, NAND(B, B)) or NAND(NAND(A, NAND(B, B)), NAND(A, NAND(B, B))). And by doing the same thing for ¬A·B we get NAND(NAND(B, NAND(A, A)), NAND(B, NAND(A, A))). And finally to get A·¬B + ¬A·B we can use... **WAIT WAIT WAIT WHAT IS EVEN GOING ON!?**

Okay sorry I was a bit carried away, and to be honest that was a dumb way to implement the XOR gate with NAND gates as it uses too many NAND gates.

The correct way to make the XOR gate is as such:
- N1 = NAND(A, B)
- N2 = NAND(A, N1) and N3 = NAND(B, N1)
- XOR = NAND(N2, N3)

And that was 4 NAND gates, much better compared to the bazillion NAND gates above! But why does it work?

The truth table comes again for the rescue!

| A | B | N1 = NAND(A, B) | N2 = NAND(A, N1) | N3 = NAND(B, N1) | XOR = NAND(N2, N3) |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 | 0 |

You know what they say, truth tables don't lie :)

And for the XNOR gate we can just plug in a NOT gate made from a NAND gate right at the end to flip the output Q, making that only 5 NAND gates!

<img width="827" height="221" alt="image" src="https://github.com/user-attachments/assets/331851e6-ebf9-429f-84e3-44167ef0d892" />

<img width="745" height="669" alt="image" src="https://github.com/user-attachments/assets/41b3f9aa-976a-4c71-ae36-5dd05a16ffd2" />

In real life, in almost every IC (integrated circuit) ever produced, there are only NAND gates in them and because it is universal, the IC can have every gate possible, so that's cool :)

### 03.4. Everything from NOR

Since we already fought through everything from NAND, this part would be super easy!

**NOR(A, B) = ¬(A+B)**

| Gate | Build | *Why it works* | Number of NOR gates |
|---|---|---|---|
| NOT | NOR(A, A) | ¬(A+A) = ¬A | 1 |
| OR | NOT(NOR(A, B)) | ¬¬(A+B) = A+B | 2 |
| AND | NOR(¬A, ¬B) | ¬(¬A+¬B) = A·B (De Morgan) | 3 |
| NAND | NOT(AND(A, B)) | inverts the AND gate | 4 |

<img width="655" height="407" alt="image" src="https://github.com/user-attachments/assets/3f24f723-adaa-4b74-acfb-4e0d7974a5a1" />

<img width="1035" height="602" alt="image" src="https://github.com/user-attachments/assets/888227a9-b3a3-43cf-a3d0-b15d86dd3e3b" />

And of course the XOR and XNOR gates:
- N1 = NOR(A, B)
- N2 = NOR(A, N1) and N3 = NOR(B, N1)
- XNOR = NOR(N2, N3)
- XOR = NOT(XNOR)

And of course I will still give you the truth table for clarification!

| A | B | N1 = NOR(A, B) | N2 = NOR(A, N1) | N3 = NOR(B, N1) | XNOR = NOR(N2, N3) | XOR = NOT(XNOR) |
|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 0 | 1 | 0 |

Same old same old drill from here!

<img width="797" height="215" alt="image" src="https://github.com/user-attachments/assets/cff7ccde-2eac-4d37-bce6-af91d16dbe6a" />

<img width="668" height="787" alt="image" src="https://github.com/user-attachments/assets/fe26f281-1e39-4d6a-90da-43067fcc7727" />

### 03.5. Pattern to remember

At this point I am sure that you have been noticing the pattern sneaking in the two previous sections :)

```
NAND:  tie inputs → NOT      invert inputs → OR       invert output → AND
NOR:   tie inputs → NOT      invert inputs → AND      invert output → OR
```

Also if you have been reading closely, you would realize the even closer relationship between the NAND and NOR gates as they are really duals of each other. All recipes of the NAND gate become of the NOR gate by just swapping AND with OR. So somehow you can cheese the second thing by knowing the first thing :)

### 03.6. The costs in Minecraft

The discovery that one can build almost any new logic gates or logic functions with just the two universal gates is truly great in my opinion, I was really fascinated by that! But the greatness kind of dies down when the chip goes from the drawing board into the real world as a product as there will be costs in manufacturing, which is a new and very important variable to be taken into consideration.

However here we do every build in Minecraft so beside paying the price of buying Minecraft, you don't have to spend another Euro or Dollar or Vietnamese Đồng :) but there are still costs such as redstone management and build time.

And as I already covered in the first doc, a redstone torch can be used for a NOT gate by switching it on and off, so it is very natural to build a NOR gate by wiring every input to **one redstone torch**, as only one input being on is enough for the torch to switch itself off. But to build a NAND gate every input needs its own torch, and then to get the final output you just need to wire every torch output together to one output, so the wire is on if any torch is on, which is basically ¬A+¬B which is equal to ¬(A·B) according to De Morgan.

*(The craziest difference in my opinion though is the optimal redstone torch count for an AND gate (3) and an OR gate (0).)*

Therefore NOR gates "cost" less to implement in Minecraft, but I would leave this debate open because there is always room for fine-tuning and improvement!

---

## Wrapping Up

And that's a wrap on Boolean algebra and universal gates! We used a bit of help from Boolean algebra's magic and our best friend De Morgan's laws into full **NAND-only** and **NOR-only** gates and not forgetting the 4-gate XOR/XNOR trick, and compared their real-world versus Minecraft "manufacturing costs" (where redstone torch inversion quietly favors NOR).

### What's Next?
Now that we have combinational logic, universal building blocks, and memory (latches & flip-flops) in the repo, it's time to bridge back to **number systems and binary arithmetic** - turning those gates into actual binary representations, adders, and small computation modules.

See you in the next doc!
