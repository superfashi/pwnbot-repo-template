This repository is used by pwnbot-ng for automatic exploit throwing.

## Directory layout

```
.                               # Repo root
├── .default-image              # Default image building context
│   └── Dockerfile              # Dockerfile for default image
├── service-example             # Service name, must match the name defined in services.yaml
│   └── config-example          # Exploit name
│       ├── config.yaml         # (optional) Configurations for the exploit
│       ├── Dockerfile          # (optional) Per-exploit Dockerfile
│       └── exploit             # Exploit entrypoint, must be executable
│   └── preprocess              # (optional) Preprocess script
├── config.yaml                 # Global config for pwnbot itself
├── README.md                   # This file
├── services.yaml               # Configurations for competition services
├── submit_flag                 # Binary for submitting flag
└── teams.yaml                  # Configurations for competition teams
```

## Configurations

### Global configurations

Configure global settings in `config.yaml`. See example file for all available options.

### Default Image

Default image built for exploits should be put under `.default-image` folder under root.

The default image will be tagged with `pwnbot/default-image`, so you can use `FROM` to reuse the default image.

> [!NOTE]  
> If the default image is modified, all images that are dependent on it will be rebuilt automatically. If you do not want this behavior, you could simply copy the content in the default image's Dockerfile.

### Service preprocessing

If needed, create an executable `preprocess` file in service directories. See example file for usage.

If `preprocess` is not executable, it is ignored.

> [!CAUTION]  
> The preprocess script will be run directly on the host environment, and therefore should only contain code that processes data and never code that runs unsafe exploits or commands.

### Exploit configurations

Create `config.yaml` in exploit directories for per-exploit settings. See example files for available options.

> [!IMPORTANT]  
> Please configure `concurrent_connections` accurately inside `config.yaml`, if not using the default 1 connection.

## Flag submission

The `submit_flag` executable will be called with the flag to submit as the first argument. If the executable exits without any error, it is seen as a successful submission.

## Traffic obfuscation

The `obfuscate_traffic` keys in config are for enabling obfuscation.

This means the traffic will pass through a TUN device, and obfuscation will be employed on Layer 3 (IP) packet level.

## Adding services

Add services to `services.yaml`. See example file for configuration format.

## Adding exploits

Each exploit is under directory `<service_name>/<exploit_name>`.

To add a new exploit, simply create such a directory and put files in it. There must be one `exploit` file inside the directory and it must be executable.

If a `Dockerfile` is present, the image will be built with the exploit folder as the building context. And the resulting image will be used for running the exploit. Otherwise the [defaule image](#default-image) is used.

When running, the exploit folder will be readonly bind mount into `/exploit` and `/exploit/exploit` will be executed. A **per-exploit** persistent folder will be bind mount into `/persistent`.

> [!WARNING]  
> Please be careful of race conditions when using persistent folder, since the same exploit will use the same persistent folder even when running against different teams. If needed, please use per-team file, or a parallel-access safe database engine such as sqlite3.

Two arguments (host, port) will be given to the executable: `/exploit/exploit <host> <port>`.

Environment variables are provided in this order of precedence (latter overrides former):
  1. Built-in variables: `PWNLIB_NOTERM=true`, `PWNLIB_REMOTE=true`, `PWNLIB_HOST=<host>`, `PWNLIB_PORT=<port>`, `PYTHONUNBUFFERED=1`
  2. Service extra parameters from `services.yaml` (capitalized and prepended with `PWNLIB_`)
  3. Team extra parameters from `teams.yaml` (capitalized and prepended with `PWNLIB_`)

If you use pwntools, you may access these arguments via args, for example:

```python
from pwn import *

if args.REMOTE:
    io = remote(args.HOST, args.PORT)
else:
    io = process("./pwnable")
```
