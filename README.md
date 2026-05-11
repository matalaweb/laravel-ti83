<p align="center"><img src="docs/hero.svg" width="300" alt="Laravel TI-83"></p>

# Laravel TI-83

**The PHP framework for web artisans. If it runs Doom, it runs Laravel.**

Laravel TI-83 is a port of the Laravel framework to the TI-83 Plus graphing calculator, the 6 MHz Z80 machine that got you through Algebra II. Following the Go, Rust, COBOL, Fortran, Brainfuck, Assembly, Binary, HolyC and Apollo Guidance Computer ports, we felt the community deserved a framework with 24 KB of RAM, a 96×64 pixel display, and a proven ability to be confiscated.

> The landing page is at [docs/index.html](docs/index.html). Press any key.

> **Disclaimer:** This is a parody project by [ParableSoft](https://parablesoft.com). It is not affiliated with, endorsed by, or related to Laravel, Laravel LLC, Taylor Otwell, or any Laravel contributor or company. Laravel is a trademark of Laravel LLC. It is also not affiliated with Texas Instruments, id Software, or your math teacher. Nothing here works, by design. The TI-BASIC is real.

## Requirements

- A TI-83 Plus. Zilog Z80 at 6 MHz. 24 KB of user RAM. 96×64 pixels, one colour, and it is grey.
- Four AAA batteries, plus one CR1616 so your app survives changing the AAA batteries.
- A 2.5 mm link cable. Somebody in your class has one.
- A math class. Laravel TI-83 is not tested outside of one.
- Alternatively, the `jsTIfied` or `CEmu` emulators, which run on the phone you were not allowed to have.

## Installation

**Step 1:** Borrow the link cable.

**Step 2:** Press `2nd` `LINK`, choose `RECEIVE`, and do not unplug for 24 minutes.

**Step 3:** `ERR:MEMORY`. Press `2nd` `MEM`, delete Drug Wars, try again.

Alternatively, type it in by hand. It is 1,200 lines, and the keyboard has one `Output(` key and it is behind `PRGM` `I/O` `6`.

To confirm the installation, run the included welcome program:

```
prgmWELCOME
```

See [WELCOME.txt](WELCOME.txt). It is real TI-BASIC, it tokenizes with TokenIDE or SourceCoder, and it really prints the welcome screen.

## PRGM

PRGM replaces Artisan. Every command is a program, and every program name is **eight characters, uppercase, no exceptions.**

```
prgmARTISAN

  1:MKCTRL      make:controller
  2:MKMODEL     make:model
  3:MIGRATE     migrate
  4:SERVE       serve
  5:TINKER      tinker
  6:TEST        test
  7:CLRLISTS    migrate:fresh
```

`prgmSERVE` displays `DONE` and returns to the home screen. The server is running. It will keep running until you press `ON`, which is the only interrupt and also the power button.

## Lists ORM

Lists replaces Eloquent. Models are lists. There are six of them, `L1` through `L6`, and that is your schema.

```
L1 → users
L2 → posts
L3 → comments
L4, L5, L6 → reserved for Mr. Hendricks' quadratic regression homework
```

- Each list holds **999 elements**. A model with more than 999 rows is two models.
- **Relationships** are two lists whose indices line up. You keep them lined up by hand. This is how it was in math class and it is how it will be now.
- **Columns** are not available. A user is a number. Pick a number that means something to you.
- **Soft deletes** are supported. `ClrList L1` is soft because the CR1616 remembers.
- `migrate:fresh` is `ClrAllLists`. It is also what happens when all five batteries die at once, so back up your production database with `2nd` `LINK` to the kid next to you.

## Output(

Output( replaces Blade. Views render to the home screen: **8 rows, 16 columns.** This is the design system.

```
Output(1,1,"WELCOME TO LARAVEL
Output(3,1,"USER: "+Str1
Output(8,1,"PRESS ENTER
```

Closing quotes and parentheses are optional at the end of a line, and leaving them off saves a byte, so leave them off. Lowercase letters require a hack and are banned from the SAT. Tailwind integration ships with a complete `TAILWIND` program. It has one colour. Dark mode is turning the contrast up with `2nd` `▲`.

## Group

Group replaces Composer. Packages are group files, and group files are sent over the link cable.

```
prgmGROUP
  REQUIRE: SANCTUM
  SENDING... (24 min)
  DO NOT UNPLUG
```

`UNGROUP` exists. It overwrites every variable you have with the ones in the package, and asks you to confirm each one, individually, with `2:Overwrite`. There is no lock file. The lock file is the cable.

## Migrations

Migrations are supported. `prgmMIGRATE` runs `SetUpEditor L1,L2,L3` and your schema exists.

`migrate:rollback` is `ClrList`. `migrate:fresh` is `ClrAllLists`. `migrate:status` is `2nd` `MEM` `2:Mem Mgmt/Del`, and if you see `Drug Wars` in there, that is also your status.

## Pause

Pause replaces queues. A job is dispatched with `Pause`, and it resumes when someone presses `ENTER`. Horizon is not required; the dashboard is the person sitting next to you, who can see your screen.

## Scheduler

The scheduler requires a clock. The TI-83 Plus does not have one. Scheduled tasks run when you press `ENTER`, and `->daily()` means "once a day, when you remember."

The TI-84 Plus has a clock. It is not supported. If it has a clock, it can afford a real framework.

## ERR:

ERR: replaces exceptions. Every error offers `1:Quit` and `2:Goto`. `2:Goto` takes you to the line. That is the stack trace, and it is better than most.

| TI-83 | Laravel |
|---|---|
| `ERR:SYNTAX` | `ParseError` |
| `ERR:DOMAIN` | `ValidationException` |
| `ERR:ARGUMENT` | `TypeError` |
| `ERR:MEMORY` | `OutOfMemoryError`, but also `ERR:MEMORY` |
| `ERR:DIM MISMATCH` | your relationship lists are not the same length |
| `ERR:UNDEFINED` | `ModelNotFoundException` |
| `ERR:BREAK` | the teacher pressed `ON` |

## Sanctum

Sanctum keeps its name. Authentication is **Press-to-Test mode**. The proctor is the identity provider, and the only way to log out is a link cable and another calculator that is already logged out.

## Networking

The TI-83 Plus has a 2.5 mm link port. It connects to one other calculator, with a cable, at a speed we are not going to print.

| Feature | Laravel | Laravel TI-83 |
|---|---|---|
| HTTP | Yes | `Send(L1)` and `Get(L2)` |
| WebSockets | Via Reverb | The cable |
| Concurrency | Many | One. They must be within 1 metre |
| CDN | Yes | The student in the next row |
| TLS | Yes | The teacher cannot see your screen from the front |
| Rate limiting | Configurable | The bell |

```
:Send(L1
:Get(L2
```

Your app serves exactly one client at a time, they have to be in the same room, and both of you have to look like you are doing the problem set.

## Benchmarks

<p align="center"><img src="docs/benchmark.svg" width="560" alt="Minutes of uptime in math class"></p>

Methodology: each framework was deployed at the start of a 48-minute period. Requests per second were recorded and then confiscated. We measured **minutes of uptime in math class**. Laravel TI-83 wins decisively. Doom was also tested and also wins, which is the point.

## Learn: From Zero to ERR:MEMORY

Our video series takes you from a borrowed cable to a confiscated calculator.

1. **Finding the Link Cable** (varies)
2. **Your First `Output(`** (3 min)
3. **Eight Characters, Uppercase: Naming Things** (11 min)
4. **Hiding the Screen From Mr. Hendricks** (ongoing)
5. **2:Goto** (∞)

## Laracon

Our maintainers will be presenting **"If It Runs Doom, It Runs Laravel"** at the next Laracon. Slides will be 96×64 and passed around on a link cable.

## Coming Soon

See [ROADMAP.md](ROADMAP.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Pull requests must be written in TI-BASIC. Program names are eight characters, uppercase. Leave the closing parentheses off.

## License

MIT. Texas Instruments owns the calculator, id Software owns Doom, and your school owns the calculator if you get caught.

## About ParableSoft

Laravel TI-83 is a joke. ParableSoft is not. We build CPQ, manufacturing, CRM, and AI workflow software for manufacturers, distributors, and dealers of highly configurable products, as our own SaaS platforms, licensable core technology, or fully custom solutions. We invest the time to understand your business before we write a single line of code, and we write it on screens with more than 96 pixels across.

If you need software built, get in touch at [hello@parablesoft.com](mailto:hello@parablesoft.com) or [parablesoft.com](https://parablesoft.com).
