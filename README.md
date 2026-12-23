# Nand2Tetris — From NAND Gates to a Computer

In my physics research at UC Santa Barbara, I used simulations to study
particle collisions. I wanted to understand how a computer executes the
code behind a simulation, so I completed all 12 Nand2Tetris projects,
from building logic gates to writing a compiler and an operating system.

## 🎮 Project Showcase — NimSum

A strategy game I developed in Jack for Project 9,
based on the mathematical theory of Nim.

https://github.com/user-attachments/assets/afe2c35e-2b1c-41c3-a58e-949859878ab0

## What I Built

- Boolean logic and arithmetic
- Registers and memory
- A 16-bit CPU and computer architecture
- Assembler
- Virtual machine translator
- Jack compiler
- Jack operating system
- NimSum game

## What I Learned

### Modularity and Abstraction

When I wrote NimSum, the question on my mind was whether a move would
leave my opponent in a losing position. I could spend my time thinking
about game theory because I could already use Jack to describe a move,
even though I hadn't written my Jack compiler yet.

The order of the projects made that lesson stick. In Project 9, I could
create an array to keep track of the piles. By Project 12, I was on the
other side of that same interface, figuring out how to find a free block
of memory for the array. I could change how the allocator searched for
space without changing a single rule of Nim.

### How Physics Shaped My Approach to Computer Systems

One habit I brought from physics is asking which details I can safely
ignore. I can use pressure and temperature to describe a gas without
tracking every molecule. I also want to know when that description
breaks down.

Building a computer gave me a chance to design some of those boundaries
myself. When I built a chip, I had to make sure its behavior matched
what the next chip expected. Sometimes I got curious about what it took
to keep that promise one level further down.

### Looking Inside the Black Box

The course gave me a D flip-flop as a primitive for building registers.
I could use it, but I still couldn't explain how a circuit remembers a bit.

Reading beyond the course, I learned how two cross-coupled NAND gates
form an SR latch. What caught my attention was that a latch can hold a
bit reliably even if its initial state at power-up is unpredictable.
Feedback explains how it keeps a value. Setting or resetting it gives
us a known value to keep.

That raised another question. If signals take time to propagate, how
can I reason about a whole computer one clock cycle at a time? Learning
about setup and hold times helped me understand the physical conditions
that make that simple clocked model work.

### Implementing Binary Division

Writing division for the Jack OS felt like rediscovering long division.
In decimal, I have to work out which digit belongs next in the quotient.
In binary, I only have to decide whether a particular multiple of the
divisor fits.

For example, to divide 37 by 5, I can try 20, 10, and 5 in descending
order. All three fit in turn, leaving 2. Those choices give me
`111` in binary, or 7. Doubling the divisor and working back down let
me build the quotient one bit at a time.

## Reflections

I started with the Vim extension in VS Code. By the time I switched to
Neovim with LazyVim, I was reaching for Vim motions even when writing
ordinary documents.

I also experimented with local models through Ollama before setting up
GitHub Copilot in Neovim. The harder part was figuring out when to turn
autocomplete off. Sometimes I could accept a suggestion much faster
than I could explain it. When learning a new algorithm, I got more out
of writing my own version first and then asking AI to review it for
mistakes or suggest a different approach.

## What's Next

I'm interested in how machine learning can help us study physical
systems. One question I want to explore is how a neural network learns
from simulation data. I'll start with the mechanics of training. When I call
`loss.backward()` in PyTorch, what happens underneath? My next step is
to derive the gradients for a small neural network by hand, implement
backpropagation in NumPy, and compare the results with PyTorch's autograd.
