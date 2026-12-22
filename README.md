# Numa Home

**Your household's photographs, at home.** Numa Home runs on your own NAS
and shows every photograph in the house in a browser: on the sofa, on a
phone, on the TV. Raws look the way [Numa](https://github.com/simmmmm/Numa)
develops them, with your edits on them. Faces and words are found the way
the Numa app finds them, on your NAS. Nothing goes to the cloud.

One container. No database server, no separate machine-learning container.

![Numa Home in a browser: the photographs by month, a bar for a card in the NAS, the filters by who took them, and the scrubber with the years on the right](docs/timeline.webp)

More on [numa.photo/numa-home](https://numa.photo/numa-home), and every page
explained in [the guide](https://guide.numa.photo/numa-home).

## Install

Numa Home is one Docker image for x86-64 and arm64,
`ghcr.io/simmmmm/numa-home`. Docker picks the right one by itself.

Save this as `compose.yaml` (the same file is [in this repository](compose.yaml)):

```yaml
services:
  numa-home:
    image: ghcr.io/simmmmm/numa-home:latest
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    environment:
      - TZ=UTC
      - NUMA_HOME_PROXY=
    ports:
      - "8283:8283"
    volumes:
      - ./photos:/photos
      - ./sent:/sent
      - ./data:/data
```

Change the left side of each volume to a folder on your machine, then:

```sh
docker compose up -d
```

Open `http://<host>:8283` and make the first account. It can make one for
everyone else. On a NAS with a Docker app (UGREEN, Synology, QNAP, Unraid,
Portainer), make a project or stack and paste the same file.

On the first start the face and search models are downloaded (about
520 MB) into `/data`. The photographs are then read in the background, on
at most half the processor. The Activity page shows how far it has got and
can pause it.

**Updating:** `docker compose pull && docker compose up -d`. Accounts, names
and everything already read stay in `/data`.

### Folders

| In the container | What goes there |
|---|---|
| `/photos` | Your photographs. Writable: each library gets a `.numa` folder with its catalog. The photographs themselves are never moved or changed. |
| `/sent` | What each person sends home from the Numa apps. |
| `/data` | Accounts, thumbnails and the models. On an SSD if the photographs are on hard disks. |
| `/cards` | Optional. Where the host mounts SD cards and USB drives, read only. See below. |
| `/copy` | Optional. A second disk: every night `/photos` and `/sent` are mirrored to it, nothing ever deleted there. |

### Settings

| Variable | Default | What it does |
|---|---|---|
| `TZ` | `UTC` | Your time zone, for example `Europe/Berlin`. The night shift runs in it. |
| `NUMA_HOME_PROXY` | empty | The address or network of your reverse proxy as Numa Home sees it, comma separated (`172.18.0.1` or `172.18.0.0/16`). Gives the session cookie `Secure`, HSTS, and a sign-in limit per visitor. Leave it empty without a proxy. |
| `NUMA_HOME_NIGHT` | `1-6` | The night shift's hours: retries, checking every file, the trash, Tidy Up, the second copy. |
| `NUMA_HOME_CACHE_GB` | `8` | The size the thumbnail cache is kept within. |
| `NUMA_HOME_PORT` | `8283` | The port inside the container. |

### SD cards and USB drives

To import cards from the browser, add the folder where the host mounts
removable drives as `/cards`, read only, with `rslave` propagation so a
card put in later shows up:

```yaml
      - type: bind
        source: /media
        target: /cards
        read_only: true
        bind:
          propagation: rslave
```

### The GPU

Optional, for faster decoding on an Intel or AMD GPU: add
`devices: ["/dev/dri:/dev/dri"]` under `numa-home`.

### arm64

> **arm64 is untested.** It is built for ARM NAS models, Apple-silicon Macs
> and 64-bit Raspberry Pi boards, but nobody here has ARM hardware to try it
> on. If it does not start, or something is slow or wrong, please
> [open an issue](https://github.com/simmmmm/numa-home/issues) with your
> device and `docker logs numa-home`. If it works, an issue saying so helps
> too.

## What it does

- **A timeline of everything.** Every month in one scroll, with a scrubber
  on the right that shows where each trip is.
- **Raws, developed.** RAF, ARW, CR3, NEF, DNG and the rest, rendered with
  Numa's colour and your edits. Not the camera's small preview.
- **People.** Faces are found and grouped. Name them once and they are found
  everywhere.
- **Search in words.** Type "beach at sunset", "reiger" or "Anna and Tom in
  the snow", in English or Dutch.
- **The whole household.** An account for each person. Filter by who took a
  photograph. Albums, stars and picks are shared.
- **Send Home.** The Numa apps send photographs home: from Linux and the
  Mac's export dialog as a JPEG or as the original with its edits, and from
  the iPhone the whole Photos library, quietly, on Wi-Fi and while charging.
  The same photograph sent twice is kept once.
- **Back into Numa.** Bring a library from Home into Numa on your computer,
  edit it there, and it stays in step with Home both ways.
- **An SD card in the NAS.** Put a card in and import from the browser,
  checked file by file. Each shoot goes to the trip it belongs to, or to a
  new folder you name.
- **Your archive as it is.** Point it at the folders you already have. A
  library made by the Numa app keeps its stars, edits and names.

<table>
<tr>
<td width="50%"><img src="docs/search.webp" alt="A search for flowers, finding fourteen photographs of tulips, sunflowers, daisies and other flowers"></td>
<td width="50%"><img src="docs/photo.webp" alt="One photograph large with Open in Numa, the info button and Download; beside it the name, date, stars, Pick and Reject, the camera, the size, By and the library"></td>
</tr>
<tr>
<td width="50%"><img src="docs/tidy.webp" alt="Tidy Up: counts for Exact Copies, Unusable and Who Took These, and a set of two copies with Numa's Pick marked, Keep Best and Keep All"></td>
<td width="50%" align="center"><img src="docs/phone.webp" width="220" alt="Numa Home on a phone: the photographs by month"></td>
</tr>
</table>

## Good to know

- **Port 8283** on your own network. To reach it from outside, use a
  reverse proxy or a VPN such as Tailscale. Numa Home does not expose
  itself.
- **One writer.** Numa Home keeps a small catalog inside each library's
  `.numa` folder. Don't open those same folders over the network in the Numa
  app at the same time; use Send Home and Numa Home libraries instead. Two
  programs writing one database over SMB can damage it.
- **Video is played, not edited.** A video stands among the photographs
  and plays as the camera wrote it. A format your browser cannot play is
  still there to download.

## Source and licence

Numa Home is part of [Numa](https://github.com/simmmmm/Numa), a raw
developer for Linux, the iPhone, the iPad and the Mac. Its source is there,
under the GPL 3.0 or later. Each image is built from that repository's
release tag of the same version. The models keep their own licences, listed
in Numa's `THIRD_PARTY_LICENSES.txt`. Each version is listed under
[Releases](https://github.com/simmmmm/numa-home/releases) with its image tag.
