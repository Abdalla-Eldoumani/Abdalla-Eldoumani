# Abdalla ElDoumani

I'm in the last year of an honours computer science degree at the University of Calgary. I graduate in June 2027, and I'm looking for a new grad software role.

[abdallaeldoumani.com](https://abdallaeldoumani.com) · [resume](https://abdallaeldoumani.com/resume) · [LinkedIn](https://www.linkedin.com/in/abdallaeldoumani/) · [aamsdoumani@gmail.com](mailto:aamsdoumani@gmail.com)

In April 2026, when I should've been studying for finals, I started writing an ARM emulator. It turned into the [AArch64 Playground](https://aarch64-playground.com), and in the fall the assembly course at my university used it, with about 280 students. When I took that course, a crash gave you "Segmentation fault (core dumped)" and nothing else. Now you get this:

<a href="https://aarch64-playground.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/playground-dark.png">
    <img src="images/playground-light.png" alt="The AArch64 Playground stopped on line 17 of a program, with the registers beside the code and a message saying the address is wrong, usually because an ldr lost its equals sign">
  </picture>
</a>

## What I've built

**[AArch64 Playground](https://github.com/Abdalla-Eldoumani/aarch64-playground).** You write ARM assembly in a browser tab, step through it forwards and backwards, and see which line broke and why. It gets about 1,700 visitors a month, half of them from outside Canada. If it disagrees with the department's ARM server, the server is right, and 616 of the 621 programs I ran on both give the same result byte for byte. I lead it with Prof. Joyeeta Barai, Tan Michael Olsen and Ethan Brill. Rust, WebAssembly and Next.js.

**[A patch in the Linux kernel](https://git.kernel.org/torvalds/c/e5c438c92dff).** One of the kernel's ARM tests had reported a pass since 2021 no matter what the checks inside it found. My fix is one line, and it's merged for Linux 7.5. C. (My first open source contributions were two small pull requests to [Warp](https://github.com/warpdotdev/warp/pull/9471), the terminal, so it colours code in a few more languages now.)

**[Peregrine](https://github.com/Abdalla-Eldoumani/peregrine).** A linear algebra library for Python that reads NumPy arrays in place. Version 3.1 is faster than NumPy in every benchmark that measured cleanly, with both on the same six threads (1.57x on float32 matrix multiply at 512, 1.13x on float64 at 2048). C++, AVX2 and CUDA.

**[AEOS](https://github.com/Abdalla-Eldoumani/aeos).** An ARM64 kernel I built to learn how an operating system works. It boots on QEMU, runs programs in user mode, answers a ping, and draws a desktop with windows. It comes with Tetris. C and ARM assembly.

**[Qala](https://github.com/Abdalla-Eldoumani/qala-lang).** A small programming language where a function can promise it's pure, or say that it does I/O, and the compiler checks that it's true. It has its own virtual machine, and it also compiles to ARM64. It's on [crates.io](https://crates.io/crates/qala-cli), and you can [try it in your browser](https://qala-lang.vercel.app). Rust.

**[Maqra](https://github.com/Abdalla-Eldoumani/maqra).** 80 recitations of the Qur'an, one audio file per verse, for anyone building an app to use. The recordings belong to the reciters, and [everyayah.com](https://everyayah.com) collected them and cut them into verses. I copied all 104 GB, checked the files against the source's checksums, and put them somewhere that's easy to download from. Python. (I've also made a [tajweed trainer](https://github.com/Abdalla-Eldoumani/tajweed-trainer) and a [Qur'an and sunnah browser extension](https://github.com/Abdalla-Eldoumani/islam-extension).)

## Hackathons

**[Porchlight](https://github.com/Abdalla-Eldoumani/porchlight).** A check-in box for seniors who live alone. One press says you're OK, two ask for help. Ibrahim Ahmed built the box, and I built the server, the caregiver dashboard and the simulation. Hack the Change 2026.

**[Providence](https://github.com/hni-z/Providence-final).** An assistant that runs work on the computers you already own, from a browser, an iPhone, an Apple Watch or a Meta Quest. With Hani Zaidi, Yusef Syed and Abrahim Mohamed. Aramco Sponsor Award Winner, Hack the North 2026.

**[WellSearch](https://github.com/HunterHalvorson/WellSearch).** You type what broke on an oil well, and it finds the five closest past failures and how they got fixed. With Hunter Halvorson and Ibrahim Ahmed. Third place, DSMLC Datathon 2026.

## Teaching

I was a TA for our assembly course (CPSC 355) for three terms, the last two as the Head TA, and that finished this month. I've also built tools for two other courses: [Regex FSM](https://github.com/Abdalla-Eldoumani/regex-fsm) for theory of computation, with Ibrahim Ahmed, and the [Relational Algebra Playground](https://github.com/Abdalla-Eldoumani/relational-algebra-playground) for databases.

## Right now

For my honours thesis I'm testing how well language models write ARM assembly, by running what they write. I'm also the technical advisor for MIST (Muslim Innovators in Science and Technology), a new student club.

## Off hours

Football (soccer for all you NA peeps). They call me the Egyptian Neuer. Beyond that, bouldering and going to the gym. I also remade [Flappy Bird in ARM assembly](https://github.com/Abdalla-Eldoumani/flappy-a64), for fun.
