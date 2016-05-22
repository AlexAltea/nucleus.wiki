**Disclaimer**: At this stage this project could only be interesting for developers, not end-users. That's why I'm posting this just in r/emudev. Not everything described below is fully implemented, a big part of it are just parts I'm working on that I consider interesting and worthy of sharing

I started Nucleus about a year and a half ago, with the goal of providing fast retargetable emulation accross different host and guest platforms.
- Host platforms: Windows, Linux, Android, OS X, iOS.
- Guest plarforms: PlayStation 3 and PlayStation 4.

Before continuing. I am aware of the technical limitations of matching a cheap Android-based smartphone host with a PlayStation 4 guest but I simply consider that fact irrelevant at the moment.
Also, at this point there are some issues with many host platforms (anything but Windows, as only the Direct3D12 backend is reliable) and the PlayStation 4 frontends aren't barely able to load ELF files (more information on this below).

## CPU
The distinction between *interpreters*, *dynamic recompilers* and *static recompilers* that is commonly found in current emulators is, in my opinion, unnecessary. These three paradigms could be just called *binary translator*, and their differences would arise from having different translation units. For instance:
- Instruction: Equivalent to an interpreter.
- Block: Equivalent to fine-grained dynamic recompiler, suitable for cases where oddly handwritten machine code might make function detection hard.
- Function: Equivalent to a dynamic recompiler.
- Module: Equivalent to a static recompiler.

The compiler is heavily inspired by Xenia's backends and some books. There are not many differences aside from slightly different opcodes, and the some base compiler/assembler classes that are going to be reused across other compiler backends.

The frontends (e.g. PowerPC) also includes an JIT assembler to generate guest machine code required for testing. Unlike testing in most emulators, these are actual unit tests: An initial guest state is given, a single instruction is translated and run, and the resulting state is compared to an expected state described by the guest ISA specs. Which

![](https://i.gyazo.com/7255b132b7713f95df3f0b199a1db944.png)

## GPU
Emulating N graphics cards (RSX for PS3, R10XX for PS4, etc.) using M different backends (Direct3D12, Vulkan, Metal, etc.), will imply writing N*M translators. Translating through an intermediate representation (e.g. SPIR-V) like with the CPU binary translator could reduce this to just N+M translators. However there are other tasks remaining like managing the host GPU pipeline, resources and command submission. This is solved in Nucleus with a abstract graphics library that covers all this functionality.

Thus, any guest GPU only need to interact with this library (e.g. creating abstract resources, abstract command buffers, SPIR-V based shaders) and the backends will ensure all these inputs are properly translated to something the host system can actually work with.

## UI
Writing an UI, just reduces to using the abstract graphics library mentioned above and handling events each platform fires (mouse, keyboard, touch, gamepad).

---

## Debugger
Even with said UI library, writing a fully functional debugger that covers could be quite a complex task. The UI library is designed to provide simple interaction with installed guest apps, not to design complex development environments. I considered detaching the debugger server (i.e. the emulator itself) from the debugger client (i.e. the application that allows accessing the emulator state).

Previously, the debugger server implemented a REST API via Mongoose (HTML server) which I documented here: http://docs.nerve.apiary.io/ Some changes that I have yet to publish, including the replacement of parts where low-latency communication is required with WebSockets (e.g. guest memory management).

The debugger client is written in HTML5 as I considered the most flexible way to go, however with the documentation anyone could write a Qt/wxWidgets frontend. The debugger client takes care of pre-processing most of the data the server transmits, even instruction disassembling via http://alexaltea.github.io/capstone.js/. The previous version was written in AngularJS 1.x and now I'm transitioning it to Angular2 + TypeScript.

![https://embed.gyazo.com/2b3bdec14e73c35e7c17d70cea30a9a3.png](https://embed.gyazo.com/2b3bdec14e73c35e7c17d70cea30a9a3.png)

---

## Frontends

- PlayStation 3: 

- PlayStation 4: Having access to decrypted modules, decrypted kernel and the release of the free and open-source SDK's at https://github.com/CTurt/PS4-SDK and https://github.com/ps4dev/ps4sdk
Make it possible

More information:
- https://github.com/AlexAltea/nucleus/commit/1495301d3fd79e258df25a5647d3d7d4cb33a72d#commitcomment-17053672
- http://blog.ghettoha.xxx/executing-bsd-elfs-in-windows/

You might wonder if this 

---

**TL;DR**: Next-gen guests need next-gen emulators. Writing emulators from scratch everytime is a fun and instructive task, but feels like reinventing the wheel 90% of the time. Having a common infrastructure that simplifies the creation of modern platform emulators would be nice.