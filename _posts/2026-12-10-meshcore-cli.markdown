---
layout: post
date: 2026-12-10 12:00:00 +1200
title: "Meshcore-cli: Out of the shell, the odyssey continues"
description: "What's new with MeshCore-CLI."
image: "assets/images/2026/12/10/meshcore-cli.svg"
author: fdlamotte
categories:
  - Tools
tags:
  - CLI
  - Tools
---

The meshcore-cli project started [when I proposed a script](https://github.com/meshcore-dev/MeshCore/issues/9) to explore the companion radio protocol as Scott introduced it in late January 2025.

In my previous [blog post](https://digitalsober.wordpress.com/2025/05/29/the-odyssey-of-meshcore-cli/), written for version 1.0, I presented the tool and how it evolved from a shell command to a full meshcore client with a command line interface.

## What happened since 1.0

meshcore-cli v1.0 was released in May 2025, so more than 18 months ago. Let's have a look at the changes since then.

### Versions 1.1 and 1.2

In June, shortly after 1.0, the project moved with meshcore_py under the [meshcore-dev umbrella](https://github.com/meshcore-dev) alongside the meshcore firmware, meshcore.js, the configurator and the flasher. Version 1.1 was released in July 2025 and brought _sensor node support_ and _binary requests_. 1.2 followed in October with channel management and traces. Both were minor evolutions from 1.0.

### Version 1.3

The big release of that period was 1.3, which was introduced in November 2025 (and was maintained until February 2026). This version introduced lots of features. Some like _node discovery_ and _scope_ support were introduced to support new features from the firmware. But there were also important evolutions in the core functionalities such as the support for _rxlog_, which paved the way to _channel_echoes_. The `apply_to` command was also introduced in this release to let the user apply a command to a group of nodes responding to the same filter (you can for instance delete all nodes that have not been seen for 30 days).

### And until 1.6

After version 1.3, there were not many features. 1.4 introduced a _repeater mode_ to manage repeaters directly from the serial port. 1.5 landed after a big refactoring due to the introduction of _multibytes_.

If you've followed along, not much has happened until August 2026. In fact the tool has been quite stable, and because of changes in personal life I did not touch the code much, only following the firmware's natural evolution.

## And meshcore-cli got out of the shell

The objectives of meshcore-cli have always been to be a modular toolbox for interacting with your nodes from a computer:

* interactive debugging
* advanced scripting (in your shell scripts, using JSON output from commands)
* access to distant companions using ssh
* a client for power users

These objectives are served by two backends:

* _meshcore_py_ to access companions
* _serial communication_ with repeaters.

There are also two frontends:

* the shell (as commands can be passed through the command line)
* the _interactive mode_ using prompt_toolkit

These two frontends work mainly with the _meshcore_py_ backend, repeater mode uses its own frontend also based on _prompt_toolkit_.

Until 1.6 these two frontends lived in different worlds.

### The need to bring the shell into the interactive mode

JSON output was really interesting with the shell frontend, where output can be redirected to for instance `jq` scripts. In the following example, I just get the `.bat` field from a `req_status` command performed on a repeater (one with `fcb5` prefix).

<img alt class="mx-auto" src="/assets/images/2026/12/10/shell_redir_bat.png"  />

With the introduction of _rxlog_, I wondered how the continuous stream of data could be put to use. You can always connect in shell mode and wait for events, but it monopolizes the node. I could have introduced filtering mechanisms to meshcore-cli but was looking for something more generic. Why not bring the shell into the interactive mode?

Until then, I was considering these kinds of features for version 2. But I was still not ready for it and finally decided to do the necessary refactor. This has been the focus of the 1.6 branch.

### Redirections and pipes

The first idea was to let the user redirect the output of a command either to a file or to a shell command through pipes.

It works by prefixing the command line with the redirection operator, which can be `> file` to redirect to a new file, `>> file` to append to a file or `| cmd` to pipe through a shell command. The following example is the equivalent of the shell redirection of the previous paragraph (note that quotes are sometimes necessary).

<img alt class="mx-auto" src="/assets/images/2026/12/10/mccli_redir_bat.png"  />

With some custom scripts, it is even possible to achieve more complex output, for example using sixels. The next capture shows how one can use the `contact_markers.sh` script from the [scripts directory](https://github.com/meshcore-dev/meshcore-cli/tree/main/scripts) of the meshcore-cli distribution to display local contacts on a map. The script uses as input the result of the two commands `get coords` and `.lc` (where the dot forces JSON output for the command). The `|` symbol here is used to concatenate the result of both commands in one unique stream. The script uses the [coords2img](https://github.com/fdlamotte/coords2img) tool.

<img alt class="mx-auto" src="/assets/images/2026/12/10/node_map.png"  />

You sometimes want to inject the result of an external program in a meshcore-cli command. It can be for constructing custom messages, setting the value of some parameters or adding contacts or channels. This can be done using the input pipe `<param| cmd`, where the output of _cmd_ is substituted for `{param}` (several params can be retrieved, separated with commas).

In the following session, a `parsechan.sh` script has been used to feed `add_channel` with the name and key provided through a QR code.

<img alt class="mx-auto" src="/assets/images/2026/12/10/add_qr_chan.png"  />

The `parsechan.sh` shell script just gets channel name and key from the URL produced by the `zbarcam` command (the content of the script could have been included inline by using `sh -c`).

```bash
#!/bin/bash
zbarcam -1 --raw | awk -F'[?&=]' '{print $3, $5}'
```

Multiple _input_pipes_ can be used together and be combined with an _output_pipe_ to redirect the output of the meshcore-cli command to an external script.

### Aliases

The commands you type into the CLI can quickly get complicated, can't they? Moreover, one objective of the introduction of redirection was to expand possibilities, not to add complexity. Hence the idea of aliases.

To keep things simple, an alias stands for the whole line of CLI input. They are defined using the `alias` command and are called using the `@` prefix (only from the start of a line). The following example shows the creation of an alias for the `|'jq .bat' rs` command introduced previously (note that the `alias` command must be prefixed with `/` in the context of a contact).

<img alt class="mx-auto" src="/assets/images/2026/12/10/bat_alias_creation.png"  />

The same `bat` alias can then be removed by redefining it with an empty string as shown in the following screenshot:

<img alt class="mx-auto" src="/assets/images/2026/12/10/bat_alias_deletion.png"  />

Saving aliases can be done by redirecting the `aliases` command to a file. To restore them, you can use `aliases_load`, which takes a file as a parameter as shown in the following example, where the alias has been saved, removed and restored.

<img alt class="mx-auto" src="/assets/images/2026/12/10/alias_save_and_restore.png"  />

We could define an `@aliases_save` alias, and we could use alias parameters to let the user specify the file name. This is done using `{n}` substitution (where `n` is the parameter number). So `alias aliases_save '> {0} /aliases'` defines the alias and can then be called using `@aliases_save /tmp/aliases.json`.

Another feature of the alias definition is that it can take into account the context from which it is called (the contact we're in). In the previous definition of `@bat` we assumed that the alias would be recalled from a contact and when called from outside it would fail lamentably. `{c}` stands for the current contact, when called from within one. From the root it is replaced by the first argument instead, which shifts `{0}` to the second one. This is illustrated in the following example, where `@bat` won't work at root unless the context substitution is used:

<img alt class="mx-auto" src="/assets/images/2026/12/10/bat_alias_context.png"  />


### Handlers

Redirection introduced a way to interface meshcore-cli commands with external tools to benefit from their capabilities. But it did not really solve our issue with `rxlog` handling, mainly because it arrives in the background, with no command to deal with it. That is the job of handlers.

Handlers are a mechanism to process any incoming event by attaching a shell command to it. The output of the shell command will then be displayed on the terminal (or redirected wherever the shell command wants). Handlers can be defined for _rxlog_, _msgs_, _chan_data_ and more recently _telemetry_. A handler is defined using the `handler_attach` command, which returns the handle number, which can later be passed to `handler_detach`.

The following screenshot shows a session where a handler has been created to deal with push telemetry. It will simply show the incoming data using `jq` to colorize the output in a compact manner (the `--unbuffered` option is needed here or jq holds back its output until it feels like flushing).

<img alt class="mx-auto" src="/assets/images/2026/12/10/telemetry_handler.png"  />

The result of a `handlers` command has also been pretty-printed through `jq`. It shows that our telemetry handler has been created and gives information about it. After detaching the handler, the same command shows that there are no more handlers on this session.

Push telemetry is a very good case for the handlers mechanism. It has been introduced for sensors in firmware 1.18 and extended to repeaters in 1.19. Push telemetry has been announced [here](https://blog.meshcore.io/2026/09/14/sensor-intro) and documented [here](https://github.com/meshcore-dev/MeshCore/blob/main/docs/payloads.md#subscribe-to-telemetry-push---sensor-nodes). It has been recently added to meshcore-cli. Let's show our handler running on this feature on the following capture, where we subscribe to changes in a repeater's voltage (with a 0.5V threshold):

<img alt class="mx-auto" src="/assets/images/2026/12/10/telemetry_subscription.png"  />

The second parameter of `sub_telemetry` (first when calling it from a contact) is the duration of the subscription, and it can't exceed one hour, meaning we need to find a way to renew it regularly.

### Timers

That's where `timers` come to the rescue. They've been introduced for that use case, but we'll see they have some interesting properties. As with handlers and aliases, there is a `timer` command to create the timer, a `timer_cancel` to cancel it, while `timers` lists current timers.

In the case of `sub_telemetry`, we can set up a timer by issuing `timer -x -cSDQ_Heroes_R 20m 'sub_telemetry 1h 1:voltage:0.5'`, where the `-x` parameter asks for an immediate execution, the `-c` parameter tells that the command should be run in the context of a given contact (by default it uses the current context), `20m` is the period and the command is the last parameter.

Timers can be used to ask for a given number of executions for a command. For instance, if I want to do 10 traces to a repeater, I can use `-n10 -f` to perform the operation 10 times and inform me of the end of the timer.

<img alt class="mx-auto" src="/assets/images/2026/12/10/timer_trace.png"  />

You can also delay the execution of a command, for instance issuing `timer -cFdlWatch -n1 10 "time's up"` will delay sending the message to the watch (no need for a timer on the watch ;)).

Timers can also be used from the shell. Just keep in mind that they are cancelled as soon as the program terminates, so you'll have to use the `sleep` or `wait_key` command to delay termination. Timers have limitations too: for instance, they can't tell if a command failed, so they can't do any error management (retrying for example). Fixing that would need a profound change in the way commands are executed to better handle errors.

## So what about meshcore-cli 2.0?

In my previous blog post I introduced the necessity of a rewrite in favour of a 2.0 version. And this blog post has presented the latest features of the v1 family, which were originally planned for v2.

These features mainly add ways to extend the functionalities of meshcore-cli, by leveraging the power of external tools (`jq` for JSON processing, `mepo` for mapping, `sixel` for displaying maps, `zbarcam` for QR code processing...) and integrating their use as new commands using aliases.

While writing them, I really felt the limits of the current approach (that comes from the way the software was written, by incrementally adding functionalities) and I don't want to rework the 6k lines in a single Python file (which was a design decision to have something that can be easily copied to another machine).

Next time I need this kind of extension (or when they start to feel limited), I think I'll get back on the drawing board and design a simple kernel and start building features upon it. It will probably live next to current v1 for some time before reaching feature parity, but I really think this is becoming necessary.

In the meantime:

```bash
pipx install meshcore-cli
meshcore-cli -S
```
