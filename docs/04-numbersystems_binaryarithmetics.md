# 04. Number Systems and Binary Arithmetics

Welcome back to a fresh new doc! ( at least at the time I am writing it :) )

Let me ask you a very simple question: How does counting work? We have all learned to count 1 2 3 4 5 6 7 8 9 10 and so on and so forth, but why do numbers work like that? And now we have different systems of it? And what about converting?

Fear not, my friends, as we will walk through it together! So let's get into our first main topic of the doc!

### 04.1. Introduction to Number Systems

The way we have all learned to count goes like so: 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 et cetera. That way of counting has a proper system and it is called the decimal system or base-10, deriving from "dec" meaning ten because it contains 10 **distinct digits**: *0 1 2 3 4 5 6 7 8 9*.

Similarly we have the binary system or base-2 which even non-tech-enthusiasts also know. "Bi" means two so this system only contains 2 **distinct digits**: *0 1*. This is the number system that your everyday electronic devices run on.

The lesser known (but are still very well known) number systems are octal aka base-8 and hexadecimal aka base-16. The octal system has only 8 distinct digits (hence base-8): *0 1 2 3 4 5 6 7*. But the hexadecimal system needs 16 distinct digits and we currently only have 10 distinct digits, so engineers back then borrowed 6 first letters of the Latin alphabet to use as the 6 additional digits, therefore we have 16 distinct digits: *0 1 2 3 4 5 6 7 8 9 A B C D E F*, and we still do this today.

Those are the most common and most widely used in daily life and technology, and if you are wondering whether you can make your own number system, absolutely! Heck, no one is holding you back! For example I want base-1 number system, well okay it has only 1 distinct digit: *0*. Or even base-36, having 36 distinct digits from *0* to *Z*!

Soooo how does counting work? *(This part is pure theory and contains no Minecraft, so you can skip to the next important part right now if you want to)*

*Please note that this is how **I** understand counting with numbers now after pondering by myself on it, also this is a very technical and mechanical way to visualize counting so it is not child-friendly. And I believe that there are countless other ways to explain it, therefore I am all ears if you have different views on this.*

Let's take our everyday base-10 and starts counting from 0, so: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9. Now from here we all know next is 10, but why? I am sure that we have been taught to not write "leading zeros" in numbers, for instance no one would write "seven thousand eight hundred and ninety" as 007890, but we would write 7890. That is for a very fair reason: the leading zeros use up space... for no use, hence we don't write them down. But that does not mean they don't exist.

So we start from a single 0, but hiding are an infinite number of zeros before that, so *...000000000000*, and we start moving up at the rightmost position. So for my example I will only take 2 leading zeros: 000, 001, 002, 003, 004, 005, 006, 007, 008, 009. The rightmost position went through all 10 distinct digits, there are no digits left, so it must loop back to 0, but then we would get 000 again, so to tell that we already went through the loop once with the rightmost digit, we move the next position up one digit, so it becomes 010 aka ten! So what if we go through the loop again after reaching 019? Same thing, we loop it back to 0 and move the next position up one digit, signaling that the previous position went through a full cycle twice already, so we get 020 aka twenty!

But what then when it reaches 099? So the first (meaning rightmost) position loops back to the digit 0 and the second position bumps up, but the second position is at 9 already so we have to loop back to 0 and we have 000 again. Therefore the third position needs to be bumped up 1 value too, signaling that the previous position went through a full cycle once already, and so we get 100! Of course the same thing happens for 200, in which the third position is bumped up to 2 to signal that the second position went through a full cycle twice. The ladder keeps on climbing up from there!

The similar thing happens for the binary systems: *0, 1, 10, 11, 100, 101, 110, 111...* And the octal system: *0, 1... 7, 10, 11... 17, 20, 21...* And the hexadecimal system: *0, 1... 8, 9, A, B... F, 10, 11... 19, 1A, 1B... 1F, 20, 21...*

So that was a behemoth of raw and maybe not really useful but doesn't-hurt-to-know knowledge :) and if you have been following it, you deserve a cookie! Now let's move on to the important stuff.

### 04.2. Conversion between Number Systems

This section will be much shorter :) However there is no simple way to display every number systems in Minecraft so there will still be very little Minecraft here but it is still important to learn!

In this section because we deal with different number systems and they share the same numerals, we will add a subscript to every number, signaling the number system it is written in. For instance: 123<sub>10</sub>, 10101<sub>2</sub>, 357<sub>8</sub>, ABCD<sub>16</sub>...

