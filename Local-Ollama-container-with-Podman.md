# Local Ollama with Podman

I recommend using Ollama:

- It's local
- Ollama loads and unloads models to save memory usage when you don't need it

Of course, you can install [Ollama](https://ollama.com/) from scratch using the installation provided by Ollama.

**But, let me show you how I've installed it with Podman, using a Quadlet configuration.**

A container is easier to use and to remove. With Podman, the Quadlet helps to make a **user service** and ease the upgrade.

## Create the service

Create the `~/.config/containers/systemd/ollama.container` file containing :

```ini
[Unit]
Description=Ollama Service

[Container]
Image=docker.io/ollama/ollama
ContainerName=ollama
AutoUpdate=registry
PublishPort=11434:11434
Volume=ollama:/root/.ollama
# Because I also use ThunderAI in Thunderbird
# see https://services.addons.thunderbird.net/en-US/thunderbird/addon/thunderai/
Environment=OLLAMA_ORIGINS=moz-extension://*

[Service]
Restart=on-failure

[Install]
WantedBy=default.target
```

This is a systemd container service (a Quadlet). Now type:

```bash
systemctl --user daemon-reload
systemctl start ollama
```

After a few seconds, you can use Ollama. The "11434" port should be opened.

## Pull a model

The tiniest model with good quality is probably the `gemma3n` model (by Google). There are 2 versions:

- `e2b` smaller
- `e4b` larger

Both can easily run without a GPU.

Let's get it:

```bash
podman exec -it ollama ollama pull gemma3n:e2b
```

Then try to use it:

```bash
podman exec -it ollama ollama run gemma3n:e2b
```

## Use it with bashAssist

Create the `~/.local/share/bashassist/config` file and set this variables:

```bash
ENGINE=ollama
OLLAMA_MODEL=gemma3n:e2b
```

And now, Ollama will be use. Congratulations!

## Upgrading Ollama

With the provided Quadlet, you can simply execute:

```bash
podman auto-update
```

This will update all images you've configured in Quadlets and restart corresponding services. Simple...

For example, the last time I executed an upgrade:
```
Writing manifest to image destination
            UNIT            CONTAINER              IMAGE                       POLICY      UPDATED
            ollama.service  a689142ed986 (ollama)  docker.io/ollama/ollama     registry    true
            ipfs.service    fba0e28a9001 (ipfs)    docker.io/ipfs/kubo:latest  registry    true
```

## Uninstall Ollama container

It's simple:

```bash
systemctl --user stop ollama
rm ~/.config/containers/systemd/ollama.service
systemctl --user daemon-reload

# this can return error, sometimes systemd automatically
# cleans up everything. But, in case of...
podman rm ollama
podman volumes rm ollama
```
