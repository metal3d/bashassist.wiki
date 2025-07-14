# Local Ollama with Podman

You can install ollama from scratch using the installation provided by ollama.

But, let me show you how I've installed it with Podman, using a Quadlet configuration.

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

After a few second, you can use Ollama. The "11434" port should be opened.

## PUll a model

The tiniest model with good quality is probably the `gemma3n` model (by Google). There are 2 versions:

- `e2b` smaller
- `e4b` larger

Both can easily run without GPU.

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
