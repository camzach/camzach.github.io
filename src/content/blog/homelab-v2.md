---
title: Rebuilding My Homelab Without Docker
description: Rootless Podman, Quadlet, Traefik, and a WireGuard jump box
pubDate: 10/13/2026
heroImage: /blog/homelab.png
---

A while back I wrote about [building a homelab that manages itself](/blog/homelab/): Docker, Portainer, Nginx Proxy Manager, and a Python script holding it all together with container labels. Since then I've ripped out nearly all of it.

It's still one machine, but it has been a ship of Theseus. I've grown the storage a couple of times, and the hardware has been swapped out piece by piece until none of the original remains. What I rebuilt this time was the software, and I'm pretty proud of how it turned out.

## Why leave Docker and Portainer?

A few things were bugging me:

- **My config wasn't versionable.** Portainer keeps your stacks inside its own volume. I wanted my whole setup in a git repo, where I could diff it and roll it back.
- **Portainer's community and enterprise editions rubbed me the wrong way.** I didn't love where the line between free and paid was drawn.
- **I wanted more direct control.** As I got more comfortable managing the system, a web UI on top of it started to feel like it was in the way.

I also wanted rootless containers. That's what pushed me toward [Podman](https://podman.io/). It's also a useful skill: my work has been moving toward Podman because of Docker Desktop's licensing for businesses, so I get to learn it properly on my own hardware.

## The big bang

The migration was all at once. I dug into the Portainer volume to pull out my compose files, then tried running them with `podman compose`. Some of the fields I was using aren't supported, so I decided to go all in on the native approach instead.

That native approach is [Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html). A Quadlet is a small declarative file (`.container`, `.pod`, `.network`, `.volume`) that systemd turns into a real service. A container looks like this:

```ini
[Container]
Image=docker.io/some/image
Pod=my-stack.pod
Volume=my-stack-data:/data
AutoUpdate=registry

[Service]
Restart=always
```

Starting, stopping, logging, ordering and restarting are all things systemd already does, so I don't need a separate tool to manage any of it.

My deploy process is pretty low-tech: edit a file, `systemctl --user daemon-reload`, restart the service, all over SSH. It's not a pipeline, and I'm fine with that.

The one thing I miss is Portainer's web interface, and honestly, not very much. The new setup is more secure and more consistent, and since it's all text anyway, I'm not sure what a UI would add.

## Keeping the files tidy

The hardest part was getting a clean layout, and a lot of it was UID/GID trouble. Some images expect to run as root, and rootless Podman remaps user IDs, so I spent a while untangling who owns what.

The other half was organization. Every stack lives in its own directory in a single git repo, and Podman only looks for Quadlets in specific places. At first I used a Makefile to symlink files into place. That worked, but it never felt right.

What I settled on is `systemd-tmpfiles`. A single config file lists one rule per stack, like this:

```text
L+  %h/.config/containers/systemd/some-stack  -  -  -  -  %h/stacks/some-stack
```

systemd creates and maintains the symlinks itself. Adding a stack means adding a directory and a line, and nothing ends up in one big pile. The handful of systemd timers I use are enabled directly through systemd, which handles their symlinks the same way.

I'm quite proud of this one. It's small, but it's the part that made the whole setup feel tidy.

## Traefik replaces my script

Remember the Python script that listened for Docker events and updated Nginx Proxy Manager? It's gone, because [Traefik](https://traefik.io/) does what I always wanted that script to do. Traefik reads labels directly off the containers and builds its routes from them:

```ini
Label=traefik.enable=true
Label=traefik.http.routers.myapp.rule=Host(`myapp.home`)
Label=traefik.http.routers.myapp.entrypoints=internal
Label=traefik.http.services.myapp.loadbalancer.server.port=8080
```

It's even a bit better than my script. Traefik talks to the containers directly, so no service needs to take a real host port. The whole random-port dance from my last post just doesn't exist anymore.

## Internal and public

Traefik has two entrypoints: **internal** and **public**. Most of my services are only for me, so they only get an internal router. A few I want friends to be able to reach, and those also get a public one.

This split isn't a security feature in itself. It's just how I decide which services are visible on the internet and which aren't. But it does line up nicely with how the public side is wired up, which is the fun part.

## The jump box

I don't want my home network exposed to the internet. The old setup had a hole in that, and getting rid of it makes me feel a lot safer.

My home router now forwards zero ports. Instead, I rent a small VPS to act as a jump box:

- DNS for my public domain points at the VPS, with Cloudflare in front of it.
- The VPS runs plain `iptables` forward and masquerade rules, sending traffic straight down a WireGuard tunnel to my server.
- Since nothing at home is listening for the outside world, it's my server that dials out to the VPS to establish that tunnel.
- On the home side, the WireGuard container sits next to Traefik, and **the public entrypoint is connected to nothing else**. If traffic didn't come down the tunnel, it can't reach a public route.

That gives me exactly one ingress point, through Traefik, and no need for a Cloudflare tunnel sidecar on every service. For non-HTTP services I can still run a Cloudflare sidecar, or, in theory, add another Traefik entrypoint.

```mermaid
flowchart TD
  internet([Internet]) --> cf[Cloudflare] --> vps[VPS]
  lan([LAN])

  subgraph home[Home server]
    wg[WireGuard container] --> traefik[Traefik container]
    traefik --> svc1[Service A]
    traefik --> svc2[Service B]
    traefik --> svc3[Service C]
  end

  vps -->|WireGuard| wg
  lan --> traefik
```

## Remote access with Tailscale

For things I want to reach when I'm away but don't want on the internet at all, I use Tailscale. Remote game streaming is a good example. It runs with host networking, so those connections never touch Traefik.

## DNS and my own registry

The server now uses itself as its DNS server. That sounds minor, but it fixed a real problem. I run a private OCI registry for images I want to run on the server but don't want to publish. Before, I had to pull from `localhost`, because the server couldn't resolve `oci-registry.home` on its own. That created an annoying chicken-and-egg problem: containers couldn't start unless the registry service was already up.

Now it just pulls from `oci-registry.home` like everything else. I also dropped Gitea, since the registry was the only thing I was actually using it for.

My router is still being wonky about handing out my DNS server to the rest of the network, so some devices are still configured by hand. Some things haven't changed.

## Wrapping up

Honestly, I mostly just wanted to show this off. The rebuild took the part of my setup I was proudest of last time, the custom automation, and made it unnecessary. What's left is a git repo of text files, a lot of systemd, one ingress point, and a small VPS that's the only machine with a public face.
