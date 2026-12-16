# docker

A [fettle](https://fettleops.sh) package for Docker: the `docker` role
installs Docker Engine and starts it, and the kinds `image`, `container`,
`network`, `volume` and `compose` manage what runs on it, as Ansible's
`docker_image`, `docker_container`, `docker_network`, `docker_volume` and
`docker_compose_v2` modules do.

## Using it

Name the package in your project's `fettle.hocon`, and record it with
`fettle get`:

```hocon
dependencies {
  docker { git = "github.com/fettleops/docker", version = "0.1.0" }
}
```

```fettle
import docker.{compose, container, docker, network}

/* Docker, a web container on its own network with its API token from the
   vault, and a Compose project beside it.
   */
role app(token: secret)
  // Container logs rotate at 10 MB, three files kept.
  docker(
    users = ["deploy"],
    daemon = {
      "log-driver": "json-file",
      "log-opts": { "max-size": "10m", "max-file": "3" },
    },
  )

  network "app"

  directory "/etc/app"
    mode = 0o755
  val env = file "/etc/app/web.env"
    content = secret.concat("API_TOKEN=", token, "\n")
    mode = 0o600

  container "web"
    image = "nginx:1.27-alpine"
    ports = ["8080:80"]
    env = { "TZ": "UTC" }
    envFile = "/etc/app/web.env"
    networks = ["app"]
    on env -> recreate

  compose "/srv/whoami"
    content = """
      services:
        whoami:
          image: traefik/whoami:v1.10
          ports: ["8081:80"]
      """

group web
  host web1 at "203.0.113.10"

apply web as h -> app(secret.vault("secrets.vault", "apiToken"))
```

The first run on web1 writes `/etc/docker/daemon.json`, adds Docker's apt
repository and its signing key (which fettle fetches and checks, so the host
needs no `curl`), installs Docker Engine and the Compose plugin, puts
`deploy` in the `docker`
group, starts Docker and enables it at boot, makes the network `app`, writes
the environment file, creates and starts the `web` container, writes
`/srv/whoami/compose.yaml` and brings the project up. A second run plans
nothing. This example is the project in `examples/web`, which uses the
package from this repository with `docker { path = "../.." }`; `fettle check`
there checks it (the example vault's passphrase is `example`).

## Design

What an everyday user writes, beside Ansible's modules:

- **Engine.** Ansible has no module for it (the usual answer is a Galaxy
  role); here it is the `docker` role, with Docker's repository or the
  distribution's packages as a parameter.
- **Containers.** `docker_container` compares each of dozens of options
  with `docker inspect`. `container` takes the options an everyday
  deployment sets (image, command, ports, volumes, environment, restart
  policy, networks) and stores their SHA-256 as a label, so the comparison
  is exact: a container made from other settings, or by hand, is made
  again, and a clean run never shows a false change. An option it does not
  take is set in the image or in a Compose project.
- **Secrets.** A secret never reaches a command line, a plan or a log: it
  goes in a `0600` file that `docker` reads (`envFile`, or a Compose
  `env_file`), and that file's change fires `recreate` (or `up`).
- **Compose.** `docker_compose_v2` points at a project directory;
  `compose` also writes the compose file, from a string or `render(…)`, and
  runs `up -d` only when the file, a service's settings or an image
  changed, comparing Compose's own hashes.
- **Images.** `image` pulls a tag or digest the host lacks. Updating is a
  new tag (or digest), not a pull of a moving one, so a run's result
  depends only on the program.

## The docker role

```fettle
role docker(
  source: string = "docker",
  users: [string] = [],
  daemon: {string: json} = {},
)
```

| Parameter | Default | Meaning |
|---|---|---|
| `source` | `"docker"` | `"docker"`: Docker's own repository; `"distro"`: the distribution's packages |
| `users` | `[]` | Accounts put in the `docker` group |
| `daemon` | `{}` | The daemon's settings, written as `/etc/docker/daemon.json`; none: no file |

`daemon` takes [`daemon.json`'s
settings](https://docs.docker.com/reference/cli/dockerd/#daemon-configuration-file)
as written there, each value a string, number, bool, list or object:

```fettle
docker(
  daemon = {
    "data-root": "/srv/docker",
    "live-restore": true,
    "log-opts": { "max-size": "10m" },
  },
)
```

`"docker"` is the default because it gives the current Engine and the
Compose v2 plugin on every distribution Docker supports; distributions ship
older Engines, and some (Debian 12) no Compose v2 at all.

On every run, in this order, the role:

1. writes `daemon` as `/etc/docker/daemon.json` (`toPrettyJson`, mode
   `0644`), before the packages, so the daemon's first start already reads
   it (a `data-root` never sees data written to the default one); with no
   settings it removes the file, and the daemon runs on its defaults;
2. with `source = "docker"`, adds Docker's repository for the host
   (`download.docker.com`, by `host.codename` on Debian and Ubuntu) and its
   signing key, which fettle fetches itself and checks against its pinned
   SHA-256, so the host needs neither `curl` nor `wget`;
3. installs the packages: `docker-ce`, `docker-ce-cli`, `containerd.io` and
   `docker-compose-plugin` from Docker; from the distribution, `docker.io`
   with `docker-compose-v2` on Ubuntu and `docker-compose` on Debian 13 and
   later (Debian 12 has none), `moby-engine` and `docker-compose` on
   Fedora, `docker` and `docker-cli-compose` on Alpine;
4. puts each of `users` in the `docker` group (`groupMember`), leaving
   their other groups as they are;
5. starts the `docker` service and enables it at boot, and restarts it
   when `daemon.json` changed.

As the role owns `daemon.json`, a host's own hand-written one is replaced,
or with no `daemon` settings removed: move its settings into `daemon`.

A member of `docker` controls the Docker daemon, which runs as root: give
the group only to accounts you would give `sudo`. The two sources conflict:
to move a host from one to the other, remove the first's packages
(`package "docker.io"` with `present = false`) before the run.

## The kinds

Each kind probes with the `docker` command. On a host where Docker is still
to be installed, the plan shows them `(docker is not installed yet)` and
they are probed again once the `docker` role before them has run.

### image

```fettle
image "nginx:1.27-alpine"
image "redis@sha256:…"
image "nginx:1.25"
  present = false
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The image, by tag or digest |
| `present` | `true` | `false` removes it (`docker rmi`) |

An image is in place when `docker image inspect` finds it. One the host
lacks is pulled (`docker pull`); a tag already there is not pulled again,
even if the registry's has moved on. Docker refuses to remove an image a
container uses. A `container` pulls its own image, so an `image` is needed
only to have one ready before anything uses it.

### container

```fettle
container "web"
  image = "nginx:1.27-alpine"
  command = ["nginx", "-g", "daemon off;"]
  ports = ["127.0.0.1:8080:80"]
  volumes = ["web-data:/usr/share/nginx/html", "/srv/conf:/etc/nginx:ro"]
  env = { "TZ": "UTC" }
  envFile = "/etc/app/web.env"
  restart = "always"
  networks = ["app", "monitoring"]
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The container's name |
| `image` | (required) | The image, by tag or digest |
| `command` | `[]` | The command, in place of the image's; `[]` keeps the image's |
| `ports` | `[]` | Published ports, as `docker run --publish` takes them |
| `volumes` | `[]` | Volumes and bind mounts, as `--volume` takes them |
| `env` | `{}` | Environment variables, in plain text |
| `envFile` | `none` | A file on the host of `NAME=value` lines (`--env-file`) |
| `restart` | `"unless-stopped"` | The restart policy: `no`, `always`, `unless-stopped`, `on-failure[:n]` |
| `networks` | `[]` | Networks to join; `[]` is Docker's default bridge |
| `present` | `true` | `false` removes the container (`docker rm -f`) |

The container is made with `docker create` and started. Its settings (all
the fields but `present`) are hashed with SHA-256 into its label
`fettle.config`. It is in sync when that label is the hash of the declared
settings, it runs the image `image` names on the host now, and it is
running, or, with `restart = "no"`, ended with status 0. The plan says
what differs:

- `create (nginx:1.27-alpine)`: there is none;
- `recreate (its settings changed)`: a field changed, or it was not made by
  this program;
- `recreate (nginx:1.27-alpine is a new image)`: the tag now names another
  image than the one it runs (after a `docker pull`);
- `start`: it is as declared but stopped.

Recreating removes the container (`docker rm -f`) and makes it again, so
its own writable layer is lost: keep data in `volumes`. A new version of
the image is deployed by a new `image` tag.

`env` is plain text, seen in `docker inspect` and the `docker create`
command line. A secret goes in `envFile`, written by a `file` with
`mode = 0o600`; `docker` reads it itself, so its values are in no command
line, plan or log. As the probe cannot see that file's content, the `file`
fires the container's action `recreate` (`on env -> recreate`). Docker
keeps the values in the container's settings, so `docker inspect` shows
them to whoever may run `docker`.

The first network is given to `docker create`, and the container is
connected to the others before it starts. A network the host lacks is made
with Docker's defaults; declare a `network` for any other driver.

### network

```fettle
network "app"
network "overlay-net"
  driver = "overlay"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The network's name |
| `driver` | `"bridge"` | The network driver |
| `present` | `true` | `false` removes it (`docker network rm`) |

A network made with another driver cannot be planned, as containers may be
on it: remove it with `present = false` first. Docker refuses to remove a
network a container is on; removals run after everything else, in reverse
order, so a container declared after the network is removed before it.

### volume

```fettle
volume "app-data"
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The volume's name |
| `driver` | `"local"` | The volume driver |
| `present` | `true` | `false` removes the volume and its data |

As with a network, a volume of another driver cannot be planned, and Docker
refuses to remove one a container uses.

### compose

```fettle
compose "/srv/app"
  content = render("templates/compose.yaml", app)
compose "/srv/old"
  present = false
```

| Field | Default | Meaning |
|---|---|---|
| title | — | The project's directory |
| `content` | (required with `present`) | The compose file's text |
| `file` | `"compose.yaml"` | The compose file's name in the directory |
| `project` | the directory's name | The project's name (`docker compose -p`) |
| `present` | `true` | `false` takes the project down |

The directory is made if it is missing. The project is in sync when its
compose file holds `content` and, for every service, its containers were
made from the service's present settings (the hash `docker compose config
--hash` gives, which Compose labels each container with), run the image
its image name gives on the host now, and are up (or ended with status 0,
with restart policy `no`), with no container of a service the file no
longer has. Otherwise the run writes the file, checking it first with
`docker compose config` so a file Compose cannot read never replaces a
working one, and runs `docker compose up -d --remove-orphans`, which makes
again only what changed.

A file the project reads that `compose` does not write (an `.env` beside
the compose file, a service's `env_file`, a file a service mounts) is read
only when Compose runs, so the `file` that writes it fires an action:

| Action | Runs | For |
|---|---|---|
| `up` | `docker compose up -d --remove-orphans` | What sets a service's settings: `.env`, `env_file` |
| `restart` | `docker compose restart` | What a service reads as it starts: a mounted file |

With `present = false` the project is taken down (`docker compose down
--remove-orphans`: its containers and networks; its volumes stay) and the
compose file removed.

## First run, updates and removal

- **First run.** The role installs and starts Docker; the kinds after it
  are planned as waiting for it, and are probed and applied once it runs.
- **A new image.** Change the tag (`nginx:1.27-alpine` to
  `nginx:1.28-alpine`) in `image`, a container's `image` or the compose
  file; the next run pulls it and makes the container again.
- **A changed secret.** The `file` holding it changes, and fires
  `recreate` or `up`.
- **Daemon settings.** A change to `daemon` rewrites `daemon.json` and
  restarts Docker; containers with a restart policy come back up.
- **Removal.** `present = false` on a container, compose project, network,
  volume or image. Removals run after everything else, in reverse order,
  so declare a network, volume or image before the containers that use it:
  then they are removed first, and Docker lets it go. Declared after them,
  its removal runs first and Docker refuses it while they are there, so it
  takes a second run.

## Distributions

Tested on Ubuntu 26.04 and Debian 12, with `source = "docker"`. Docker's
repository also serves Ubuntu 22.04 and 24.04, Debian 11 and 13, Fedora and
RHEL 8 to 10 with Rocky Linux and AlmaLinux; `source = "distro"` also
covers Fedora and Alpine. Those are untested.

The tests run Docker inside a container, where the default `overlay2`
storage cannot mount, so their hosts take
`daemon = { "storage-driver": "vfs" }`. That is for the tests only: a
machine of its own keeps the default.

## License

ISC; see [LICENSE](LICENSE).
