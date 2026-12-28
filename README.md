# Abdalla Eldoumani

I'm in the last year of an honours computer science degree at the University of Calgary. I graduate in June 2027, and I'm looking for a new grad software role.

[abdallaeldoumani.com](https://abdallaeldoumani.com) | [resume](https://abdallaeldoumani.com/resume) | [LinkedIn](https://www.linkedin.com/in/abdallaeldoumani/) | [aamsdoumani@gmail.com](mailto:aamsdoumani@gmail.com)

In April 2026, when I should've been studying for finals, I started writing an ARM emulator. It turned into the [AArch64 Playground](https://aarch64-playground.com), and in the fall the assembly course at my university used it, with about 280 students. When I took that course, a crash gave you "Segmentation fault (core dumped)" and nothing else. Now you get this:

<a href="https://aarch64-playground.com">
  <picture>
    <source media="(max-width: 600px)" srcset="images/playground-phone.png">
    <source media="(prefers-color-scheme: dark)" srcset="images/playground-dark.png">
    <img src="images/playground-light.png" alt="The AArch64 Playground stopped on line 17 of a program, with a message under the code saying the address is wrong, usually because an ldr lost its equals sign">
  </picture>
</a>

## What I've built

**[AArch64 Playground](https://github.com/Abdalla-Eldoumani/aarch64-playground)** (Rust, WebAssembly, Next.js). You write ARM assembly in a browser tab, step through it forwards and backwards, and see which line broke and why. I wrote the interpreter alone in three weeks, and I've led the project since, with Prof. Joyeeta Barai. It gets about 1,700 visitors a month, half of them from outside Canada. If it disagrees with the department's ARM server, the server is right. I ran 714 of the site's own programs on both, and 710 give the same output, exit code and files, byte for byte.

**[A patch in the Linux kernel](https://git.kernel.org/torvalds/c/e5c438c92dff)** (C). One of the kernel's ARM tests had reported a pass since 2021 no matter what the checks inside it found. My fix is one line, and it's merged for Linux 7.5. (My first open source contributions were two small pull requests to [Warp](https://github.com/warpdotdev/warp/pull/9471), the terminal, so it colours code in a few more languages now.)

**[Peregrine](https://github.com/Abdalla-Eldoumani/peregrine)** (C++, AVX2, CUDA). A linear algebra library for Python that reads NumPy arrays in place, on [PyPI](https://pypi.org/project/peregrine-linalg/) as `peregrine-linalg`. A matrix product comes out with the same bits on one thread as on eight, and NumPy's doesn't. On my laptop, one core gets to 89% of its peak on a 2048 by 2048 float32 product, and NumPy gets to 87%.

**[AEOS](https://github.com/Abdalla-Eldoumani/aeos)** (C, ARM assembly). An ARM64 kernel I built to learn how an operating system works. It boots on QEMU, shares the CPU between threads, runs programs in user mode, answers a ping, and draws a desktop with windows. It comes with Tetris. Here a program in the terminal has just crashed, and everything else kept going:

<img src="images/aeos.png" width="480" alt="The AEOS desktop in QEMU: a terminal where a program has crashed and ps lists the threads, beside a game of Tetris">

**[Qala](https://github.com/Abdalla-Eldoumani/qala-lang)** (Rust). A small programming language where a function can promise it's pure, or say that it does I/O, and the compiler checks that it's true, however many calls down the print is. It has its own virtual machine, and it also compiles to ARM64. It's on [crates.io](https://crates.io/crates/qala-cli), and you can [try it in your browser](https://qala-lang.vercel.app).

**[Maqra](https://github.com/Abdalla-Eldoumani/maqra)** (Python). Verse-by-verse Qur'an audio from 43 reciters, for anyone building an app to use. The recordings belong to the reciters, and [everyayah.com](https://everyayah.com) collected them and cut them into verses. I copied 499,631 files (112 GB), hashed every one and compared them with the site's own checksum lists. A checksum can't tell you that a file holds another verse than its name says, so a speech model listened to 3,142 of them. 503 were wrong, and the repo lists what each one really holds. (I've also made a [tajweed trainer](https://github.com/Abdalla-Eldoumani/tajweed-trainer) and a [Qur'an and sunnah browser extension](https://github.com/Abdalla-Eldoumani/islam-extension).)

## If you only open a few files

- [snapshot.rs](https://github.com/Abdalla-Eldoumani/aarch64-playground/blob/main/emulator/src/snapshot.rs) is how the Playground steps backwards. It keeps what each instruction changed, not a copy of the whole machine.
- [context.asm](https://github.com/Abdalla-Eldoumani/aeos/blob/master/src/proc/context.asm) is how AEOS switches from one thread to another.
- [microkernel_avx2_f32.cpp](https://github.com/Abdalla-Eldoumani/peregrine/blob/main/src/cpu/microkernel_avx2_f32.cpp) is the inner loop of Peregrine's matrix product.
- [effects.rs](https://github.com/Abdalla-Eldoumani/qala-lang/blob/main/crates/qala-compiler/src/effects.rs) is how Qala works out what a function does from the functions it calls.

## Hackathons

**[Porchlight](https://github.com/Abdalla-Eldoumani/porchlight).** A check-in box for seniors who live alone. One press says you're OK, two ask for help. Ibrahim Ahmed built the box, and I built the server, the caregiver dashboard and the simulation. Hack the Change 2026.

**[Providence](https://github.com/hni-z/Providence-final).** An assistant that runs work on the computers you already own, from a browser, an iPhone, an Apple Watch or a Meta Quest. With Hani Zaidi, Yusef Syed and Abrahim Mohamed. Aramco Sponsor Award Winner, Hack the North 2026.

**[WellSearch](https://github.com/HunterHalvorson/WellSearch).** You type what broke on an oil well, and it finds the five closest past failures and how they got fixed. With Hunter Halvorson and Ibrahim Ahmed. Third place, DSMLC Datathon 2026.

## Teaching

I was a TA for our assembly course (CPSC 355) for three terms, the last two as the Head TA, until December 2026. I've also built tools for two other courses: [Regex FSM](https://github.com/Abdalla-Eldoumani/regex-fsm) for theory of computation, with Ibrahim Ahmed, and the [Relational Algebra Playground](https://github.com/Abdalla-Eldoumani/relational-algebra-playground) for databases. From April 2026 to January 2027 I was also the technical advisor for MIST (Muslim Innovators in Science and Technology), a new student club.

## Right now

For my honours thesis I'm testing how well language models write ARM assembly, by running what they write.

## Off hours

Football (soccer for all you NA peeps). They call me the Egyptian Neuer. Beyond that, bouldering and going to the gym. I also remade [Flappy Bird in ARM assembly](https://github.com/Abdalla-Eldoumani/flappy-a64), for fun.
