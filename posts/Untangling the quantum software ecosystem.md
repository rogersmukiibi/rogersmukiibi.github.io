Getting into quantum computing is already scary, but once you conjure up the courage and start, it gets scarier. It is the classic tale manifested: the more you know, the more you know how much you don't know. The hardware ecosystem is already a mess, in the sense that there are many approaches and no one has come to a conclusion on one. Everyone developing hardware will claim an advantage over the others. Sometimes it's a legit milestone, and other times rivals will prove that the results were not as legitimate as claimed. So hardware is not even close to an entry point in quantum computing. It's okay to have no idea which hardware is out there. Forget trapped ions and superconducting circuits, it's okay. After all, it is already expensive to even get your hands dirty with quantum hardware.

So where can one focus their entry-level efforts? The software. Quantum programming, as it is called, is much cheaper and lower-hanging fruit if you are interested in contributing to the quantum ecosystem. I have been trying to contribute to quantum for the last 2 years, and I have noticed one challenge: just like hardware, the software ecosystem is also a mess.

When you come in, you might be quickly introduced to Qiskit, maybe because it has the highest number of tutorials, and once you learn it, IBM gives you some free compute credits to play with. But once you go deep into the application end, you realize there is more to quantum programming than Qiskit.

It is akin to learning programming: you start with Python only to learn that there is more to writing code than Python. Okay, that might be a thing of the past since LLMs write the code nowadays, but I hope you get the point. However, the classical programming languages were developed for a specific purpose, and their use cases are well defined. Yes, they might cut across, but rarely. If you want to develop a website, you will hardly think of C/C++, but you would also not bother learning JavaScript if your main focus is robotics. Is there an understanding like this in quantum programming? What is my go-to language? What is the intended purpose of each language?

Here is the honest answer I found: there is no "go to language" in quantum, at least not in the way there is in classical programming. And that is a big part of why it feels so messy.

Think about why classical languages exist. C exists because you need to talk to memory and hardware directly. JavaScript exists because browsers needed it. Each language grew out of a different _problem_. In quantum, almost everything is Python, and almost everything works on the same model: you build a circuit of gates, then run it. The tools mostly differ in _who built them and what they were built to run on_, not in what problem they solve. IBM built Qiskit for IBM machines. Google built Cirq for Google machines. Amazon built Braket as a gateway to hardware from several vendors, and NVIDIA built CUDA-Q around its GPUs.

Part of my confusion went away when I stopped treating all these names as competitors. They sit at different levels, and the levels are what matter. Classical computing has the same idea: machine code at the bottom, assembly above it, languages like C and Python above that, then tools that generate code for you.

**Level 1: The assembly layer (OpenQASM, Quil, QIR)**

At this level you list gates on numbered qubits. You write "apply a Hadamard gate to qubit 0, then a CNOT from qubit 0 to qubit 1", and that is all. There are no libraries or reusable building blocks.

OpenQASM is the best known. It started at IBM and is now an open specification. Version 3 added loops, conditionals, and timing control. Quil is Rigetti's equivalent. QIR is a different kind of thing: it is built on LLVM, the compiler infrastructure behind many classical languages, and aims to be a common middle layer.

Almost nobody writes in this layer by hand for real work, though it is a good way to learn what circuits really are. Its job is to be the shared format that tools use to hand circuits to each other and to hardware. Just like in classical computing, the thing you write and the thing the machine runs are not the same.

Below even this layer sits the real hardware control: microwave pulses, lasers, and calibration. You might never touch it, and that is fine.

**Level 2: The Python SDKs (Qiskit, Cirq, PennyLane and others)**

This is where the division and confusion live. You build circuits as Python objects, then simulate them, optimize them, and send them to hardware. The SDK also does the compiling step (called transpiling), which rewrites your circuit into the gates and qubit layout a specific machine supports.

The SDK handles the bookkeeping, but you are still thinking in gates. You choose which gates go where. The libraries give you ready-made pieces, but those pieces are fixed implementations that someone wrote by hand.

This is also where most of the fragmentation lives. Every vendor wants you inside their SDK, so there are many of them, and they translate to each other imperfectly. Even the shared OpenQASM format has this problem. Most SDKs can export it, but importing it is still patchy in several of them.

Q# from Microsoft is a different case. It is a full language with types and structure, closer to classical programming, though you still work with gates.

**Level 3: The high-level layer (Classiq, Qualtran)**

Here you stop thinking in gates and start describing intent. The comparison from the chip design world helps. Chip designers rarely place transistors by hand. They write a description in a language like Verilog, and software synthesizes the circuit.

Classiq follows that idea. You write a model of what the program should do and add limits such as maximum qubits or maximum depth. A synthesis engine then searches for a circuit that meets them and targets your chosen hardware. If you change the limit, you get a different circuit without rewriting anything.

Qualtran, from Google, works at a similar altitude but for a different purpose. It builds large algorithms from reusable blocks and counts what they would cost on a future fault-tolerant machine. 

**How the layers fit together**

A program can flow downward through all of them. You describe the algorithm at level 3, a tool produces a Python circuit at level 2, and that circuit exports to OpenQASM at level 1, which the hardware stack turns into pulses. In practice most people skip level 3 and write at level 2.

So the choice of framework is really two questions. At which level do I want to work? And whose hardware do I want to reach?

This post was inspired by my attempt to add a code panel to [QubitBoard](https://rogersmukiibi.com/QubitBoard/). For now, I will keep using Cirq, and I am leaving QubitBoard with OpenQASM 3. I will keep exploring the different languages in greater detail in later posts.

One opinion before I close: all quantum languages should be expected to import and export OpenQASM seamlessly, just like most classical languages can talk to each other through C.

---
**Title**: Untangling the quantum software ecosystem
**Subtitle**: Getting into quantum computing is already scary, but once you conjure up the courage and start, it gets scarier.
**Tags**: #learning #quantum #qubitboard
**Date**: 2026-12-11
**Type**: learning
**Status**: post
---
