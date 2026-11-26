# COSMOS Wi-Fi Lab: Bufferbloat and Queueing Latency

## Overview

This lab makes queueing delay visible on a Wi-Fi link. We create a controlled bottleneck on the AP's Wi-Fi egress interface, saturate it with one TCP flow, and continuously measure round-trip time with `ping`. The goal is to observe how a large drop-tail queue can keep throughput high while latency rises sharply, and how active queue management reduces that latency.

In this lab, we will look for the classic bufferbloat sawtooth: RTT or queue backlog gradually rises as TCP increases its sending rate, then drops when packets are lost and TCP reduces its window. 

Estimated completion time: 90-120 minutes.

---

## Background

Bufferbloat occurs when a bottleneck link has an excessively large queue. A loss-based TCP flow keeps increasing its congestion window until the queue fills and packets are dropped. While the queue is full, every packet inherits the standing queueing delay. The link may still deliver high throughput, but latency for short packets becomes large and variable.

The queueing delay at a rate-limited bottleneck is approximately:

$$
d_{\text{queue}} \approx \frac{Q}{R}
$$

where $Q$ is the queue backlog in bits and $R$ is the bottleneck rate in bits per second. A 500 kB backlog at 8 Mbit/s corresponds to roughly:

$$
\frac{500{,}000 \times 8}{8{,}000{,}000} = 0.5\ \text{s}
$$

That is the essence of bufferbloat: useful throughput and harmful latency can coexist.

In this lab, the AP sends a saturated TCP stream to one client. Ping requests travel from the client to the AP, but ping replies travel from the AP back to the client through the AP's Wi-Fi egress queue. Therefore the measured RTT includes queueing delay at the AP.

We compare two queue disciplines:

- **Drop-tail FIFO behind a token-bucket rate limiter:** the queue can grow large, so RTT may rise under load. With one TCP flow, RTT or queue backlog may show a ramp/drop sawtooth.
- **AQM:** `fq_codel` or `cake` keeps the standing queue short, so latency under load should stay much lower.

We use `sb4` because its RF matrix gives a clean, cabled Wi-Fi link. The matrix isolates the radios; the bottleneck is created in Linux with `tc`.

---

## Results

Expected qualitative results:

- Idle RTT should be small and stable.
- With the large drop-tail FIFO, loaded RTT should increase substantially, often to tens or hundreds of milliseconds.
- RTT should return toward idle values after the bulk transfer stops.
- With AQM, loaded RTT should remain much lower, and the sawtooth should be reduced or absent.
- Throughput with `tbf` should be close to the configured rate in both drop-tail and AQM phases.
- The queue backlog samples from `tc -s qdisc show` should support the RTT observations.

A clean sawtooth is likely but not guaranteed. CUBIC may sit near a full queue for a while before dropping its window, and Wi-Fi retries or rate changes can make the pattern irregular.

---

## Run my experiment

Use five terminals:

- **Console terminal:** testbed reservation, node imaging, and RF matrix.
- **AP traffic terminal:** root shell on `node1-4`; AP setup, `tc`, and the `iperf3` client.
- **AP monitor terminal:** second root shell on `node1-4`; live `tc` queue log during each load.
- **Client terminal:** root shell on `node1-5`; client setup, `ping`, and the `iperf3` server.
- **Local results terminal:** your own computer; copy result files from the nodes and parse them.

### Set up the testbed

In the console terminal, connect to `sb4` during your reservation:

```bash
ssh YOUR_USERNAME@console.sb4.cosmos-lab.org
```

Image and power the two nodes:

```bash
omf load -i baseline.ndz -t node1-4,node1-5 -r 0
omf tell on -t node1-4,node1-5
```

Wait for the nodes to boot. In three new terminals on your own computer, open the AP traffic, AP monitor, and client shells:

```bash
ssh -J YOUR_USERNAME@console.sb4.cosmos-lab.org root@node1-4
```

```bash
ssh -J YOUR_USERNAME@console.sb4.cosmos-lab.org root@node1-4
```

```bash
ssh -J YOUR_USERNAME@console.sb4.cosmos-lab.org root@node1-5
```

Keep all five terminals open. Every command below is run in the terminal named in its heading.

### Configure the RF matrix

In the console terminal, inspect the matrix state:

```bash
curl -s http://am-rt1.cosmos-lab.org:5054/rfmatrix/status
```

Matrix port 4 is cabled to `node1-4`, and port 5 is cabled to `node1-5`. Both switch 4 and switch 5 should be labeled `WiFi/WiMAX`. Set the AP-client path to 0 dB and isolate nearby unused paths:

```bash
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":4,"portB":5,"att":0}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":3,"portB":4,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":3,"portB":5,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":3,"portB":6,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":4,"portB":6,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":5,"portB":6,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s http://am-rt1.cosmos-lab.org:5054/rfmatrix/status
```

Each `POST` calls the RF matrix attenuation API directly. The final status should show the path between ports 4 and 5 at 0 dB.

### Set up the AP

In the AP traffic terminal, install the required tools and load the Wi-Fi driver:

```bash
apt-get update
apt-get install -y hostapd iperf3 iw rfkill iproute2
modprobe ath9k
iw dev
```

The commands below use `wlp3s0`. If `iw dev` shows a different wireless interface name, use that name everywhere in this lab.

Configure and start the AP:

```bash
iw reg set US
rfkill unblock wifi
ip link set wlp3s0 up
ip addr flush dev wlp3s0

cat > /etc/hostapd/airtime.conf <<'EOF'
interface=wlp3s0
driver=nl80211
ssid=bufferbloat-lab
hw_mode=g
channel=1
wpa=2
wpa_key_mgmt=WPA-PSK
rsn_pairwise=CCMP
wpa_passphrase=bufferbloat-lab-2026
EOF

ip addr add 192.168.100.1/24 dev wlp3s0
hostapd -B /etc/hostapd/airtime.conf
```

We use 802.11g channel 1 to keep the setup close to the COSMOS AP/client tutorial.

### Set up the client

In the client terminal, install the required tools and load the Wi-Fi driver:

```bash
apt-get update
apt-get install -y wpasupplicant iperf3 iw rfkill iproute2 iputils-ping
modprobe ath9k
iw dev
```

Again, substitute the interface name shown by `iw dev` if it is not `wlp3s0`.

Configure the client, start `wpa_supplicant`, assign the Wi-Fi address, and start the `iperf3` server:

```bash
iw reg set US
rfkill unblock wifi
ip link set wlp3s0 up
ip addr flush dev wlp3s0

cat > /etc/wpa_supplicant/airtime.conf <<'EOF'
network={
    ssid="bufferbloat-lab"
    key_mgmt=WPA-PSK
    psk="bufferbloat-lab-2026"
}
EOF

wpa_supplicant -B -i wlp3s0 -c /etc/wpa_supplicant/airtime.conf
ip addr add 192.168.100.20/24 dev wlp3s0
iperf3 -s -D
```

Repeat this link check until `iw` reports `Connected to`:

```bash
iw dev wlp3s0 link
```

Then verify traffic over Wi-Fi:

```bash
ping -c 3 192.168.100.1
```

In the AP traffic terminal, confirm that the AP sees the client:

```bash
iw dev wlp3s0 station dump
```

### Observe the probes in terminal logs

For each phase, run the probes directly in three terminals. `tee` shows every log line in the terminal and saves the same line to the file used by the parser. Keep the client `ping` and AP queue monitor running while the AP sends bulk traffic.

`ping -D` records absolute timestamps. A 0.05 s interval gives enough samples to see ramps and drops. The `iperf3` client runs on the AP and sends to the server on the client, so both the bulk TCP data and ping replies leave through the AP Wi-Fi egress queue. `-P 1` keeps one TCP flow so oscillations are not averaged across flows.

### Measure the unshaped baseline

In the AP traffic terminal, inspect the current qdisc:

```bash
tc qdisc show dev wlp3s0
```

In the client terminal, start the ping and leave it running:

```bash
mkdir -p /root/bufferbloat-results/unshaped
ping -D -i 0.05 -c 800 -W 2 192.168.100.1 | tee /root/bufferbloat-results/unshaped/ping.txt
```

In the AP monitor terminal, start the live queue log and leave it running:

```bash
mkdir -p /root/bufferbloat-results/unshaped
while true; do
  date +%s.%N
  tc -s qdisc show dev wlp3s0
  sleep 0.5
done | tee /root/bufferbloat-results/unshaped/queue.txt
```

In the AP traffic terminal, run the load:

```bash
mkdir -p /root/bufferbloat-results/unshaped
sleep 2
date +%s.%N | tee /root/bufferbloat-results/unshaped/load-start.txt
iperf3 -c 192.168.100.20 -P 1 -t 35 -J | tee /root/bufferbloat-results/unshaped/iperf.json
date +%s.%N | tee /root/bufferbloat-results/unshaped/load-end.txt
iw dev wlp3s0 station dump | tee /root/bufferbloat-results/unshaped/ap-stations.txt
```

After `iperf3` finishes and `load-end.txt` is written, press Ctrl-C in the AP monitor terminal. Wait for the client ping to finish before starting the next phase.

### Create the large drop-tail bottleneck

In the AP traffic terminal, add a token-bucket filter with a large derived FIFO queue:

```bash
tc qdisc replace dev wlp3s0 root handle 10: tbf rate 8mbit burst 64kbit latency 500ms
tc -s qdisc show dev wlp3s0
```

In the client terminal:

```bash
mkdir -p /root/bufferbloat-results/drop_tail
ping -D -i 0.05 -c 800 -W 2 192.168.100.1 | tee /root/bufferbloat-results/drop_tail/ping.txt
```

In the AP monitor terminal:

```bash
mkdir -p /root/bufferbloat-results/drop_tail
while true; do
  date +%s.%N
  tc -s qdisc show dev wlp3s0
  sleep 0.5
done | tee /root/bufferbloat-results/drop_tail/queue.txt
```

In the AP traffic terminal:

```bash
mkdir -p /root/bufferbloat-results/drop_tail
sleep 2
date +%s.%N | tee /root/bufferbloat-results/drop_tail/load-start.txt
iperf3 -c 192.168.100.20 -P 1 -t 35 -J | tee /root/bufferbloat-results/drop_tail/iperf.json
date +%s.%N | tee /root/bufferbloat-results/drop_tail/load-end.txt
iw dev wlp3s0 station dump | tee /root/bufferbloat-results/drop_tail/ap-stations.txt
```

After `iperf3` finishes and `load-end.txt` is written, press Ctrl-C in the AP monitor terminal.

`tbf rate 8mbit` makes 8 Mbit/s the bottleneck, below the normal Wi-Fi data rate. `burst 64kbit` gives the token bucket enough room for packets larger than one MTU. `latency 500ms` sizes the inner FIFO; it does not add propagation delay. With no child AQM qdisc, the inner queue behaves as a drop-tail FIFO.

This is the main phase in which to look for the sawtooth.

### Add active queue management

Keep the same 8 Mbit/s rate limit and add `fq_codel` as the child qdisc. In the AP traffic terminal:

```bash
tc qdisc replace dev wlp3s0 root handle 10: tbf rate 8mbit burst 64kbit latency 500ms
tc qdisc replace dev wlp3s0 parent 10:1 handle 20: fq_codel target 5ms interval 100ms limit 1000
tc -s qdisc show dev wlp3s0
```

In the client terminal:

```bash
mkdir -p /root/bufferbloat-results/drop_tail_fq_codel
ping -D -i 0.05 -c 800 -W 2 192.168.100.1 | tee /root/bufferbloat-results/drop_tail_fq_codel/ping.txt
```

In the AP monitor terminal:

```bash
mkdir -p /root/bufferbloat-results/drop_tail_fq_codel
while true; do
  date +%s.%N
  tc -s qdisc show dev wlp3s0
  sleep 0.5
done | tee /root/bufferbloat-results/drop_tail_fq_codel/queue.txt
```

In the AP traffic terminal:

```bash
mkdir -p /root/bufferbloat-results/drop_tail_fq_codel
sleep 2
date +%s.%N | tee /root/bufferbloat-results/drop_tail_fq_codel/load-start.txt
iperf3 -c 192.168.100.20 -P 1 -t 35 -J | tee /root/bufferbloat-results/drop_tail_fq_codel/iperf.json
date +%s.%N | tee /root/bufferbloat-results/drop_tail_fq_codel/load-end.txt
iw dev wlp3s0 station dump | tee /root/bufferbloat-results/drop_tail_fq_codel/ap-stations.txt
```

After `iperf3` finishes and `load-end.txt` is written, press Ctrl-C in the AP monitor terminal.

`fq_codel` performs fair queueing and controlled-delay dropping. `target 5ms` is the standing-queue delay it tries to keep small, `interval 100ms` is the monitoring window, and `limit 1000` bounds the number of queued packets. The `tbf` rate is unchanged, so the comparison isolates queue management.

Optional: if `cake` is available, try it as an all-in-one shaper/AQM. In the AP traffic terminal:

```bash
tc qdisc replace dev wlp3s0 root cake bandwidth 8mbit
tc -s qdisc show dev wlp3s0
```

In the client terminal:

```bash
mkdir -p /root/bufferbloat-results/cake
ping -D -i 0.05 -c 800 -W 2 192.168.100.1 | tee /root/bufferbloat-results/cake/ping.txt
```

In the AP monitor terminal:

```bash
mkdir -p /root/bufferbloat-results/cake
while true; do
  date +%s.%N
  tc -s qdisc show dev wlp3s0
  sleep 0.5
done | tee /root/bufferbloat-results/cake/queue.txt
```

In the AP traffic terminal:

```bash
mkdir -p /root/bufferbloat-results/cake
sleep 2
date +%s.%N | tee /root/bufferbloat-results/cake/load-start.txt
iperf3 -c 192.168.100.20 -P 1 -t 35 -J | tee /root/bufferbloat-results/cake/iperf.json
date +%s.%N | tee /root/bufferbloat-results/cake/load-end.txt
iw dev wlp3s0 station dump | tee /root/bufferbloat-results/cake/ap-stations.txt
```

After `iperf3` finishes and `load-end.txt` is written, press Ctrl-C in the AP monitor terminal.

### Copy and parse the measurements

In the local results terminal, copy the result files from both nodes:

```bash
mkdir -p bufferbloat-results

scp -J YOUR_USERNAME@console.sb4.cosmos-lab.org -r root@node1-4:/root/bufferbloat-results/. bufferbloat-results/
scp -J YOUR_USERNAME@console.sb4.cosmos-lab.org -r root@node1-5:/root/bufferbloat-results/. bufferbloat-results/
```

Then summarize idle, loaded, and recovery RTT plus delivered throughput:

```bash
python3 - unshaped drop_tail drop_tail_fq_codel cake rf_6db rf_12db rf_18db <<'PY'
import json
import re
import sys
from pathlib import Path

def pct(values, p):
    s = sorted(values)
    if not s:
        return None
    idx = min(len(s) - 1, int(p * len(s)))
    return s[idx]

def summarize(label, values):
    if not values:
        print(f"  {label}: no samples")
        return
    s = sorted(values)
    print(f"  {label}: n={len(s)} median={s[len(s)//2]:.2f} ms "
          f"p95={pct(s, 0.95):.2f} ms max={s[-1]:.2f} ms")

for tag in sys.argv[1:]:
    path = Path("bufferbloat-results") / tag
    if not path.is_dir():
        print(f"skipping {tag}: no results directory")
        continue

    samples = []
    with open(path / "ping.txt") as f:
        for line in f:
            t = re.search(r"^\[([\d.]+)\]", line)
            rtt = re.search(r"time=([\d.]+) ms", line)
            if t and rtt:
                samples.append((float(t.group(1)), float(rtt.group(1))))

    with open(path / "load-start.txt") as f:
        start = float(f.read().strip())
    with open(path / "load-end.txt") as f:
        end = float(f.read().strip())

    idle = [r for t, r in samples if t < start]
    loaded = [r for t, r in samples if start <= t <= end]
    recovery = [r for t, r in samples if t > end]

    with open(path / "iperf.json") as f:
        data = json.load(f)
    stream = data["end"]["streams"][0]
    bits = max(
        stream.get("sender", {}).get("bits_per_second", 0),
        stream.get("receiver", {}).get("bits_per_second", 0),
    )

    print(f"{tag}: delivered {bits / 1e6:.2f} Mbit/s")
    summarize("idle", idle)
    summarize("loaded", loaded)
    summarize("recovery", recovery)
PY
```

The script uses ping timestamps and the saved load interval to report median, 95th percentile, and maximum RTT for each phase. The `iperf` JSON gives delivered throughput. The `tc` queue file is inspected separately for backlog and drops. The blocks below plot these measurements.

### Visualize the measurements

Generate RTT, queue, throughput, and zoomed RTT plots in a `plots/` directory. Phases without result directories are skipped, so the optional `cake` phase is not required.

```bash
python3 <<'PY'
import re
from pathlib import Path

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

RESULTS = Path("bufferbloat-results")
PLOTS = Path("plots")
PLOTS.mkdir(exist_ok=True)

PHASES = [
    ("unshaped", "Unshaped"),
    ("drop_tail", "Drop-tail tbf"),
    ("drop_tail_fq_codel", "tbf + fq_codel"),
    ("cake", "cake"),
    ("rf_6db", "RF 6 dB"),
    ("rf_12db", "RF 12 dB"),
    ("rf_18db", "RF 18 dB"),
]
MAIN_PHASES = PHASES[:4]


def read_rtt(path):
    values = []
    for line in path.read_text().splitlines():
        match = re.match(r"^\[([\d.]+)\].*time=([\d.]+) ms", line)
        if match:
            values.append((float(match.group(1)), float(match.group(2))))
    return values


def read_queue(path):
    samples = []
    current = None
    backlogs = []
    drops = []
    overlimits = []
    multipliers = {"": 1, "K": 1024, "M": 1024 ** 2, "G": 1024 ** 3}

    for line in path.read_text().splitlines():
        if re.fullmatch(r"\d+\.\d+", line):
            if current is not None:
                samples.append((
                    current,
                    max(backlogs or [0]),
                    max(drops or [0]),
                    max(overlimits or [0]),
                ))
            current = float(line)
            backlogs = []
            drops = []
            overlimits = []
            continue
        if current is None:
            continue

        match = re.search(r"backlog\s+([\d.]+)([KMG]?)b\s+(\d+)p", line)
        if match:
            backlogs.append(float(match.group(1)) * multipliers[match.group(2)])

        match = re.search(r"\(dropped (\d+), overlimits (\d+)", line)
        if match:
            drops.append(int(match.group(1)))
            overlimits.append(int(match.group(2)))

    if current is not None:
        samples.append((
            current,
            max(backlogs or [0]),
            max(drops or [0]),
            max(overlimits or [0]),
        ))
    return samples


measurements = {}
for tag, label in PHASES:
    path = RESULTS / tag
    required = [
        path / "ping.txt",
        path / "queue.txt",
        path / "load-start.txt",
        path / "load-end.txt",
    ]
    if not all(item.is_file() for item in required):
        continue
    measurements[tag] = {
        "label": label,
        "start": float((path / "load-start.txt").read_text().strip()),
        "end": float((path / "load-end.txt").read_text().strip()),
        "rtt": read_rtt(path / "ping.txt"),
        "queue": read_queue(path / "queue.txt"),
    }

created = []


def save_rtt_plot(tag, title, filename):
    if tag not in measurements:
        return
    item = measurements[tag]
    fig, ax = plt.subplots(figsize=(10, 4))
    x = [t - item["start"] for t, _ in item["rtt"]]
    y = [r for _, r in item["rtt"]]
    ax.plot(x, y, linewidth=1, color="#1f77b4")
    ax.axvspan(0, item["end"] - item["start"], color="0.88", label="bulk load")
    ax.set_xlabel("Time relative to load start (s)")
    ax.set_ylabel("RTT (ms)")
    ax.set_title(title)
    ax.grid(alpha=0.3)
    ax.legend(loc="upper left")
    fig.tight_layout()
    fig.savefig(PLOTS / filename, bbox_inches="tight")
    plt.close(fig)
    created.append(PLOTS / filename)


save_rtt_plot("drop_tail", "RTT with large drop-tail queue", "rtt_drop_tail.png")
save_rtt_plot(
    "drop_tail_fq_codel",
    "RTT with tbf + fq_codel",
    "rtt_drop_tail_fq_codel.png",
)

main_tags = [tag for tag, _ in MAIN_PHASES if tag in measurements]
durations = [measurements[tag]["end"] - measurements[tag]["start"] for tag in main_tags]
load_duration = sorted(durations)[len(durations) // 2] if durations else 0

fig, ax = plt.subplots(figsize=(10, 5))
for tag in main_tags:
    item = measurements[tag]
    x = [t - item["start"] for t, _ in item["rtt"]]
    y = [r for _, r in item["rtt"]]
    ax.plot(x, y, linewidth=1, alpha=0.8, label=item["label"])
if durations:
    ax.axvspan(0, load_duration, color="0.88", label="bulk load")
ax.set_xlabel("Time relative to load start (s)")
ax.set_ylabel("RTT (ms)")
ax.set_title("RTT comparison: unshaped, drop-tail, and AQM")
ax.grid(alpha=0.3)
ax.legend(loc="upper left")
fig.tight_layout()
fig.savefig(PLOTS / "rtt_phase_comparison.png", bbox_inches="tight")
plt.close(fig)
created.append(PLOTS / "rtt_phase_comparison.png")

fig, axes = plt.subplots(2, 1, figsize=(10, 7), sharex=True)
for tag in main_tags:
    item = measurements[tag]
    x = [t - item["start"] for t, _, _, _ in item["queue"]]
    backlog_kib = [b / 1024 for _, b, _, _ in item["queue"]]
    dropped = [d for _, _, d, _ in item["queue"]]
    overlimited = [o for _, _, _, o in item["queue"]]
    axes[0].plot(x, backlog_kib, linewidth=1, alpha=0.8, label=item["label"])
    axes[1].plot(x, dropped, linewidth=1, alpha=0.8, label=f"{item['label']} drops")
    axes[1].plot(
        x,
        overlimited,
        linewidth=1,
        linestyle="--",
        alpha=0.8,
        label=f"{item['label']} overlimits",
    )
if durations:
    axes[0].axvspan(0, load_duration, color="0.88", label="bulk load")
    axes[1].axvspan(0, load_duration, color="0.88")
axes[0].set_ylabel("Backlog (KiB)")
axes[0].set_title("Queue samples during the bulk transfer")
axes[0].grid(alpha=0.3)
axes[0].legend(loc="upper left")
axes[1].set_xlabel("Time relative to load start (s)")
axes[1].set_ylabel("Cumulative counters (packets)")
axes[1].grid(alpha=0.3)
axes[1].legend(loc="upper left", fontsize="small")
fig.tight_layout()
fig.savefig(PLOTS / "queue_backlog_and_drops.png", bbox_inches="tight")
plt.close(fig)
created.append(PLOTS / "queue_backlog_and_drops.png")

print("created: " + ", ".join(str(path) for path in created))
PY
```

The queue parser takes the largest backlog, drop, and overlimit values in each `tc` sample. When both `tbf` and a child qdisc are present, this avoids counting the same queued packets twice. Solid lines show qdisc drops; dashed lines show shaping overlimits.

#### Plot throughput

The time-series lines use `iperf`’s one-second reported sending rates. The bar chart uses `max(sender, receiver)`, matching the summary parser.

```bash
python3 <<'PY'
import json
from pathlib import Path

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

RESULTS = Path("bufferbloat-results")
PLOTS = Path("plots")
PLOTS.mkdir(exist_ok=True)

PHASES = [
    ("unshaped", "Unshaped"),
    ("drop_tail", "Drop-tail tbf"),
    ("drop_tail_fq_codel", "tbf + fq_codel"),
    ("cake", "cake"),
    ("rf_6db", "RF 6 dB"),
    ("rf_12db", "RF 12 dB"),
    ("rf_18db", "RF 18 dB"),
]

series = []
summary = []

for tag, label in PHASES:
    path = RESULTS / tag / "iperf.json"
    if not path.is_file():
        continue

    data = json.loads(path.read_text())
    intervals = data.get("intervals", [])
    if not intervals:
        continue

    x = [float(item["sum"]["start"]) for item in intervals]
    y = [item["sum"]["bits_per_second"] / 1e6 for item in intervals]
    stream = data["end"]["streams"][0]
    reported = max(
        stream.get("sender", {}).get("bits_per_second", 0),
        stream.get("receiver", {}).get("bits_per_second", 0),
    ) / 1e6

    series.append((label, x, y))
    summary.append((label, reported, sum(y) / len(y)))
    print(f"{tag}: reported={reported:.2f} Mbit/s, interval mean={sum(y)/len(y):.2f} Mbit/s")

if not series:
    raise SystemExit("No iperf.json results found.")

fig, ax = plt.subplots(figsize=(10, 4))
for label, x, y in series:
    ax.plot(x, y, linewidth=1.2, alpha=0.85, label=label)
ax.axhline(8, color="black", linestyle="--", linewidth=1, label="8 Mbit/s tbf target")
ax.set_xlabel("Time from iperf start (s)")
ax.set_ylabel("Throughput (Mbit/s)")
ax.set_title("iperf throughput vs time")
ax.grid(alpha=0.3)
ax.legend(loc="lower right")
fig.tight_layout()
fig.savefig(PLOTS / "throughput_vs_time.png", bbox_inches="tight")
plt.close(fig)

fig, ax = plt.subplots(figsize=(10, 4))
for label, x, y in series:
    zoom = [(t, rate) for t, rate in zip(x, y) if 10 <= t < 20]
    if zoom:
        ax.plot(
            [t for t, _ in zoom],
            [rate for _, rate in zoom],
            linewidth=1.2,
            marker="o",
            markersize=2,
            alpha=0.85,
            label=label,
        )
ax.axhline(8, color="black", linestyle="--", linewidth=1, label="8 Mbit/s tbf target")
ax.set_xlabel("Time from iperf start (s)")
ax.set_ylabel("Throughput (Mbit/s)")
ax.set_title("iperf throughput, 10-20 s")
ax.set_xticks(range(10, 21, 2))
ax.grid(alpha=0.3)
ax.legend(loc="lower right")
fig.tight_layout()
fig.savefig(PLOTS / "throughput_zoom_10_20.png", bbox_inches="tight")
plt.close(fig)

fig, ax = plt.subplots(figsize=(8, 4))
labels = [label for label, _, _ in summary]
values = [reported for _, reported, _ in summary]
bars = ax.bar(labels, values, color="#1f77b4", alpha=0.85)
ax.bar_label(bars, fmt="%.2f", padding=3)
ax.axhline(8, color="black", linestyle="--", linewidth=1, label="8 Mbit/s tbf target")
ax.set_ylabel("Throughput (Mbit/s)")
ax.set_title("Reported throughput by phase")
ax.set_ylim(0, max(values) * 1.2)
ax.grid(axis="y", alpha=0.3)
ax.legend(loc="upper right")
fig.tight_layout()
fig.savefig(PLOTS / "throughput_summary.png", bbox_inches="tight")
plt.close(fig)

print("created: plots/throughput_vs_time.png, plots/throughput_zoom_10_20.png, plots/throughput_summary.png")
PY
```

This produces the full throughput trace, the 10–20 s throughput zoom, and a reported-throughput bar chart. The 8 Mbit/s reference line marks the configured `tbf` bottleneck in the shaped phases.

#### Zoom in on RTT from 10 to 20 seconds

Use the same relative-time alignment as the RTT plots above. All plotted points are within the bulk-load interval.

```bash
python3 <<'PY'
import re
from pathlib import Path

import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

RESULTS = Path("bufferbloat-results")
PLOTS = Path("plots")
PLOTS.mkdir(exist_ok=True)

PHASES = [
    ("unshaped", "Unshaped"),
    ("drop_tail", "Drop-tail tbf"),
    ("drop_tail_fq_codel", "tbf + fq_codel"),
    ("cake", "cake"),
    ("rf_6db", "RF 6 dB"),
    ("rf_12db", "RF 12 dB"),
    ("rf_18db", "RF 18 dB"),
]


def percentile(values, p):
    s = sorted(values)
    index = min(len(s) - 1, int(p * len(s)))
    return s[index]


records = []

for tag, label in PHASES:
    phase = RESULTS / tag
    ping_path = phase / "ping.txt"
    start_path = phase / "load-start.txt"

    if not ping_path.is_file() or not start_path.is_file():
        continue

    start = float(start_path.read_text().strip())
    samples = []

    for line in ping_path.read_text().splitlines():
        match = re.match(r"^\[([\d.]+)\].*time=([\d.]+) ms", line)
        if not match:
            continue

        t = float(match.group(1)) - start
        rtt = float(match.group(2))

        if 10 <= t <= 20:
            samples.append((t, rtt))

    if not samples:
        print(f"{tag}: no RTT samples in 10-20 s window")
        continue

    records.append((label, samples))
    rtts = [r for _, r in samples]
    print(
        f"{tag}: n={len(rtts)} "
        f"median={sorted(rtts)[len(rtts)//2]:.2f} ms "
        f"p95={percentile(rtts, 0.95):.2f} ms "
        f"max={max(rtts):.2f} ms"
    )

if not records:
    raise SystemExit("No RTT samples found in 10-20 s window.")

fig, ax = plt.subplots(figsize=(10, 4))

for label, samples in records:
    ax.plot(
        [t for t, _ in samples],
        [r for _, r in samples],
        marker="o",
        markersize=2,
        linewidth=1.1,
        alpha=0.85,
        label=label,
    )

ax.set_xlim(10, 20)
ax.set_xticks(range(10, 21, 2))
ax.set_xlabel("Time relative to load start (s)")
ax.set_ylabel("RTT (ms)")
ax.set_title("RTT zoom: 10-20 s after load start")
ax.grid(alpha=0.3)
ax.legend(loc="best")
fig.tight_layout()
fig.savefig(PLOTS / "rtt_zoom_10_20.png", bbox_inches="tight")
plt.close(fig)

print("created: plots/rtt_zoom_10_20.png")
PY
```

The zoom script prints the median, 95th percentile, and maximum RTT within the 10–20 s window for each available phase.

### Clean up

In the AP traffic terminal:

```bash
pkill -f hostapd
pkill -f iperf3
tc qdisc del dev wlp3s0 root
```

In the client terminal:

```bash
pkill -f wpa_supplicant
pkill -f iperf3
```

In the console terminal, restore matrix isolation:

```bash
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":4,"portB":5,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":3,"portB":4,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":3,"portB":5,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":3,"portB":6,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":4,"portB":6,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s -X POST -H "Content-Type: application/json" \
  -d '{"portA":5,"portB":6,"att":63}' \
  http://am-rt1.cosmos-lab.org:5054/rfmatrix/set

curl -s http://am-rt1.cosmos-lab.org:5054/rfmatrix/status
```

---

## Command reference

| Command | Why we use it |
|---|---|
| `omf load` / `omf tell on` | Image and power the COSMOS nodes. |
| `/rfmatrix/set` | Sets one RF-matrix attenuation through the matrix API. |
| `/rfmatrix/status` | Checks switch labels and attenuation. |
| `modprobe ath9k` | Loads the Wi-Fi driver on a freshly imaged node. |
| `hostapd` | Creates the WPA2 AP. |
| `wpa_supplicant` | Associates the client with the AP. |
| `iw dev ... link` | Reads signal and PHY rate from the client. |
| `iw dev ... station dump` | Reads signal, rate, and retry counters from the AP. |
| `iperf3 -s` | Runs the client-side traffic receiver. |
| `iperf3 -c ... -P 1` | Sends one saturated TCP flow from AP to client. |
| `tee` | Shows probe output in the terminal while saving it for analysis. |
| `ping -D -i 0.05` | Measures RTT frequently enough to see queue oscillations. |
| `tc qdisc ... tbf` | Creates a known rate bottleneck and large FIFO. |
| `tc qdisc ... fq_codel` | Adds active queue management under the same bottleneck. |
| `tc -s qdisc show` | Reads backlog, drops, and overlimit counters. |

---

## Lab report

Students should submit:

1. A table with idle, loaded, and recovery median/p95/max RTT and delivered throughput for unshaped, drop-tail, and AQM cases.
2. `plots/rtt_drop_tail.png`, a plot of RTT vs time for the drop-tail case with the load interval shaded.
3. `plots/rtt_drop_tail_fq_codel.png`, the same plot for the AQM case.
4. `plots/queue_backlog_and_drops.png`, or another annotated summary of queue backlog, drops, and overlimits from `tc -s`.
5. `plots/throughput_vs_time.png` and `plots/throughput_summary.png` for the throughput comparison; `plots/throughput_zoom_10_20.png` may be included as an optional focused view.
6. `plots/rtt_zoom_10_20.png` for the 10–20 s RTT comparison. `plots/rtt_phase_comparison.png` may be included as an additional full-interval comparison.
7. Short answers:
   - Why does high throughput not imply low latency?
   - What evidence shows that queueing delay increased during the load?
   - Did you observe a sawtooth? If so, describe the ramp and drop intervals. If not, explain what may have hidden it.
   - Why does `fq_codel` or `cake` reduce latency without substantially reducing bottleneck throughput?
   - Why is the attenuation-only extension less controlled than the `tc` experiment?

---

## Instructor notes

- Use `node1-4` and `node1-5` only when matrix ports 4 and 5 are labeled WiFi/WiMAX. If another pair is used, update every literal node name, matrix port, and interface name consistently.
- Pilot the `tbf` rate. Start with 8 Mbit/s; if Wi-Fi throughput is lower than expected, reduce it to 5 Mbit/s so the qdisc remains the bottleneck.
- Keep one TCP flow for the main phases. Multiple flows average out oscillation and confound the observation.
- A clean sawtooth is not guaranteed. CUBIC often produces a plateau with sudden drops rather than a linear triangle.
- The `tbf latency` parameter sizes the internal byte queue; it is not an added propagation delay.
- If `cake` is unavailable, skip that phase. The required comparison is drop-tail `tbf` versus `tbf` plus `fq_codel`.
- The RF attenuation extension is exploratory. Do not grade students on seeing a clean sawtooth there.
- The optional RF analysis section is self-contained: students copy the RF result directories into `bufferbloat-results-rf`, then parse and plot them with the RF-only commands. This keeps the earlier locally analyzed `bufferbloat-results/` tree unchanged. The RF commands fall back to `bufferbloat-results/unshaped/` if the baseline was not copied into the RF tree. The earlier general plotting scripts skip missing RF directories.
- Restore all matrix paths to 63 dB after the lab.
