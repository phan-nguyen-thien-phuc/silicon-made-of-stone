# 04. Number Systems

*(This doc will contain probably the least Minecraft in the entire project)*

Welcome back to a fresh new doc! ( at least at the time I am writing it :) )

Let me ask you a very simple question: How does counting work? We have all learned to count 1 2 3 4 5 6 7 8 9 10 and so on and so forth, but why do numbers work like that? And now we have different systems of it? And what about converting?

Fear not, my friends, as we will walk through it together! Heads up: We will only discuss about integers in this doc.

So let's get into our first main topic of the doc!

### 04.1. Introduction to Number Systems

The way we have all learned to count goes like so: 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 et cetera. That way of counting has a proper system and it is called the decimal system or base-10, deriving from "dec" meaning ten because it contains 10 **distinct digits**: *0 1 2 3 4 5 6 7 8 9*.

Similarly we have the binary system or base-2 which even non-tech-enthusiasts also know. "Bi" means two so this system only contains 2 **distinct digits**: *0 1*. This is the number system that your everyday electronic devices run on.

The lesser known (but are still very well known) number systems are octal aka base-8 and hexadecimal aka base-16. The octal system has only 8 distinct digits (hence base-8): *0 1 2 3 4 5 6 7*. But the hexadecimal system needs 16 distinct digits and we currently only have 10 distinct digits, so engineers back then borrowed 6 first letters of the Latin alphabet to use as the 6 additional digits, therefore we have 16 distinct digits: *0 1 2 3 4 5 6 7 8 9 A B C D E F*, and we still do this today.

Those are the most common and most widely used in daily life and technology, and if you are wondering whether you can make your own number system, absolutely! Heck, no one is holding you back! For example I want base-1 number system, well okay it has only 1 distinct digit: *0*. Or even base-36, having 36 distinct digits from *0* to *Z*!

Soooo how does counting work? *( this part is fully optional btw just saying :) )*

*Please note that this is how **I** understand counting with numbers now after pondering by myself on it, also this is a very technical and mechanical way to visualize counting so it is not child-friendly. And I believe that there are countless other ways to explain it, therefore I am all ears if you have different views on this.*

Let's take our everyday base-10 and starts counting from 0, so: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. Now from here we all know next is 10, but why? I am sure that we have been taught to not write "leading zeros" in numbers, for instance no one would write "seven thousand eight hundred and ninety" as 007890, but we would write 7890. That is for a very fair reason: the leading zeros use up space... for no use, hence we don't write them down. But that does not mean they don't exist.

So we start from a single 0, but hiding are an infinite number of zeros before that, so *...000000000000*, and we start moving up at the rightmost position. So for my example I will only take 2 leading zeros: 000, 001, 002, 003, 004, 005, 006, 007, 008, 009. The rightmost position went through all 10 distinct digits, there are no digits left, so it must loop back to 0, but then we would get 000 again, so to tell that we already went through the loop once with the rightmost digit, we move the next position up one digit, so it becomes 010 aka ten! So what if we go through the loop again after reaching 019? Same thing, we loop it back to 0 and move the next position up one digit, signaling that the previous position went through a full cycle twice already, so we get 020 aka twenty!

But what then when it reaches 099? So the first (meaning rightmost) position loops back to the digit 0 and the second position bumps up, but the second position is at 9 already so we have to loop back to 0 and we have 000 again. Therefore the third position needs to be bumped up 1 value too, signaling that the previous position went through a full cycle once already, and so we get 100! Of course the same thing happens for 200, in which the third position is bumped up to 2 to signal that the second position went through a full cycle twice. The ladder keeps on climbing up from there!

The similar thing happens for the binary systems: *0, 1, 10, 11, 100, 101, 110, 111...* And the octal system: *0, 1... 7, 10, 11... 17, 20, 21...* And the hexadecimal system: *0, 1... 8, 9, A, B... F, 10, 11... 19, 1A, 1B... 1F, 20, 21...*

So that was a behemoth of raw and maybe not really useful but doesn't-hurt-to-know knowledge :) and if you have been following it, you deserve a cookie! Now let's move on to the important stuff.

### 04.2. Conversion between Number Systems

This section will be much shorter :) However there is no simple way to display every number systems in Minecraft so there will still be very little or no Minecraft here but it is still important to learn!

In this section because we deal with different number systems and they share the same numerals, we will add a subscript to every number, signaling the number system it is written in. For instance: 123<sub>10</sub>, 10101<sub>2</sub>, 357<sub>8</sub>, ABCD<sub>16</sub>...

I still remember from primary school, in math class we learned about splitting a number into a sum of multiples of one and ten and hundred and so on. Until now I still cannot remember what it is called but it is basically like so: Take 123<sub>10</sub>:

123 = 1×100 + 2×10 + 3×1

And with a bit of exponentiation magic, we have: 123 = 1×10<sup>2</sup> + 2×10<sup>1</sup> + 3×10<sup>0</sup>

See the pattern yet? From right to left, the digits multiply with an increasing exponent of 10, then the values are added together and you get... the same number :) In fact, what we did was converting base-10 to base-10!

#### 04.2.1. Everything to Decimal

So the method is like so: take a number in its number system, I will use the general case: base-n, then for every digit from right to left, multiply it with n<sup>m</sup> where m starts as 0 and increase by 1 for every digit we scoot over to the left. Add every value together we will get the value of the same number in the decimal system aka base-10. For example:

10101<sub>2</sub> = 1×2<sup>4</sup> + 0×2<sup>3</sup> + 1×2<sup>2</sup> + 0×2<sup>1</sup> + 1×2<sup>0</sup> = 16 + 0 + 4 + 0 + 1 = 21<sub>10</sub>
357<sub>8</sub> = 3×8<sup>2</sup> + 5×8<sup>1</sup> + 7×8<sup>0</sup> = 3×64 + 5×8 + 7 = 192 + 40 + 7 = 239<sub>10</sub>
ABCD<sub>16</sub> = A×16<sup>3</sup> + B×16<sup>2</sup> + C×16<sup>1</sup> + D×16<sup>0</sup> = 10×4096 + 11×256 + 12×16 + 13 = 40960 + 2816 + 192 + 13 = 43981<sub>10</sub> (A<sub>16</sub> = 10<sub>10</sub>, B<sub>16</sub> = 11<sub>10</sub>, C<sub>16</sub> = 12<sub>10</sub>, D<sub>16</sub> = 13<sub>10</sub>)

So that is the way to convert other systems to decimal. But how about from decimal to the others?

#### 04.2.2. Decimal to Binary

There are actually 2 ways to do this: repeated division and powers of 2.

Repeated division: Divide the decimal number by 2 repeatedly until 1/2 = 0 (since you just get 0/2 = 0 if you keep on going, having a bunch of leading zeros), write down each remainder (0 or 1), and read the remainders from bottom to top.

For example: Let's convert 26<sub>10</sub> to binary:
- 26/2 = 13, **remainder 0**.
- 13/2 = 6, **remainder 1**.
- 6/2 = 3, **remainder 0**.
- 3/2 = 1, **remainder 1**.
- 1/2 = 0, **remainder 1**.

Therefore 26<sub>10</sub> = 11010<sub>2</sub>. That was a breeze :) How about the other thing?

Powers of 2: This is more like mental math and people usually convert in their minds with this method, even I do too :)

The powers of 2 are: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024... So to convert from decimal to binary, list the powers of 2 from right to left, pick the ones that add up to your number and place "1" at that position, and place "0" at the other positions.

For example: Let's convert 26<sub>10</sub> to binary:

26 = 16 + 8 + 2
So: 16, 8, 4, 2, 1 -> 1, 1, 0, 1, 0. Therefore 11010, 26<sub>10</sub> = 11010<sub>2</sub>.

Both are great methods and you can use any you want!

So there is actually no direct way to convert decimal straight to octal or hexadecimal because they are actually shorthands of the binary system.

#### 04.2.3. Binary to Octal and to Hexadecimal (and the other way around)

We have 2<sup>3</sup> = 8 and 2<sup>4</sup> = 16, so one octal digit is exactly 3 bits and one hexadecimal digit is exactly 4 bits (**bits** = **bi**nary uni**ts**).

So to convert binary to octal, group the 
