# Changes

What changed in each release of Oki, for the people who use it.

## 0.2.4

- When a spore stops before it is done, because it reached a limit, was stopped or failed, a Continue button under its answer carries it on.
- Stop, and the other commands, show as a plain line in the chat. Before, they looked like a message you had written.
- While a spore works, the chat shows more of what it is doing: what it says it is working on, how far a job split into parts has got, and when it is waiting on the AI model.
- While a spore works, a Wrap up button asks it to answer now with what it has. Stop still ends the work with no answer.
- A message you send while a spore works has a Remove under it until the spore reads it. Once removed, the spore never reads or answers it.
- You can write `/next` before a message to have it answered after the current work, on its own. A message without it still reaches the spore while it works.
- A long conversation with an Anthropic model keeps working. Before, every message could fail once the conversation had grown long enough to be shortened.
- Oki runs on spore 1.81.4. Once this release has opened your spores, an earlier release of Oki cannot read them.

## 0.2.3

- The Windows installer is signed by AI For Verticals, Inc, the company behind spore. Windows names it as the publisher. Windows may still warn before the installer runs, until enough people have installed it.
- A spore can look at a large picture, such as a scan or a photo from a phone. It is shown a smaller copy, and the file you gave it is not changed. Before, a picture of several megabytes could make the spore fail, on that message and on every one after it.
- A spore that looked at many pictures in one conversation keeps working. Before, the conversation could grow past what the AI model accepts.
- A follow-up message in a long conversation is answered faster and costs less with models that keep recent conversation in memory.
- A spore carries on when the AI model sends a broken reply, instead of ending its turn on an error.
- Oki runs on spore 1.78.0.

## 0.2.2

- Oki installs on a Windows PC with 4 GB of memory. The installer asked for 8 GB, and refused many PCs sold with 8 GB, which report a little less.

## 0.2.1

- Oki is free software under the GNU AGPL, version 3 only. The offer of a separate commercial licence is withdrawn.
- The source of Oki and of its chat page is public: https://github.com/RHIZOGRIP/oki and https://github.com/RHIZOGRIP/spore-plugin-web.

## 0.2.0

The first release of Oki for everyone.

- Oki for Windows 10 and 11: download the installer and open it.
- Oki for Linux: one line in a terminal.
- Start free: Oki offers the AI models that do an agent's work well, from OpenRouter, ChatGPT and Google, and from more providers once you have your first model.
- Your spores keep their conversations, memory and files on your computer, each in its own folder.
- Back up everything to one file, and restore it into a new Oki.

## 0.1.8

A test release, made to try how Oki is built and published. Not for general use.

- On Windows, Oki in the Start menu opens Oki: it starts it if needed and opens its page. A click on the icon near the clock does the same.
- Oki's logo on the Start menu entry, the installer, the icon near the clock and in Settings, Apps.
- The Start menu no longer shows a second entry, `Oki-<version>`.
- Oki asks mohdex for the models only while you use it, not every hour.

## 0.1.7

A test release, made to try how Oki is built and published. Not for general use.

- On Linux, Oki checks before it starts that you may use /dev/kvm, and says how to get that right.
- On a computer with no /dev/kvm, Oki says it would run very slowly and how to turn virtualisation on. `--no-kvm` installs it anyway.
- When Oki cannot start for another reason, it shows the error QEMU gave.

## 0.1.6

A test release, made to try how Oki is built and published. Not for general use.

- On Linux, Oki checks for virtiofsd before it starts anything, and says in one line what to install.
- A clearer message when Lima is installed but the shell does not find it.

## 0.1.5

A test release, made to try how Oki is built and published. Not for general use.

- On Linux, the message about a missing virtiofsd now shows every time, and also when an Oki that was already installed cannot start. An Oki that was already installed is never removed.

## 0.1.4

A test release, made to try how Oki is built and published. Not for general use.

- On Linux, when Oki cannot start because QEMU or virtiofsd is missing, it says which one, and how to install it on Debian or Ubuntu. A first start that fails leaves nothing behind, so starting again is enough.
- Larger text on Oki's own pages.
- Models from more providers: every provider with a model that meets spore's bar, or comes near it, is offered once you have a first model. Expert lists every text model mohdex knows.
- A link to Oki's Discord on every page, and a Questions section on the system page.

## 0.1.3

A test release, made to try how Oki is built and published. Not for general use.

- A package for Linux, beside the Windows installer.
- Release notes, taken from this file.
