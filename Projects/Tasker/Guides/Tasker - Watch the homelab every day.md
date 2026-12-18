---
type: guide
project: "[[Tasker]]"
tags: [guide, tasker, agents, observability]
updated: 2026-12-18
---

# Tasker - Watch the homelab every day

> Two scheduled workflows: the supervisor inspects the services and posts its report to `#services-watcher`; Prometheus's numbers (CPU, memory, temperature, disks, network, internet) go to `#servers-watcher`.

**Where:** Slack, then Tasker's editor in your browser · **All guides:** [[Tasker guides]]

## 1. Get the channels ready
1. In Slack, create `#services-watcher` and `#servers-watcher`.
2. In each one, invite the notification app: `/invite @<app name>`.
3. Check: the channel says the app was added.

## 2. Services watcher: the supervisor's inspection
1. **Workflows** → **New workflow**, name it `Services watcher`.
2. Add the cards, each connected to the next:

| Card | Fields |
|---|---|
| Trigger | Start `schedule`, Cron `0 8 * * *`, Timezone yours |
| HTTP call | Method `POST`, URL `http://agent-supervisor.apps.svc/a2a`, Headers `Content-Type` = `application/json` and `A2A-Version` = `1.0`, Timeout `600`, Body below |
| Condition | Path `body.result.task.status.state`, Operator `equals`, Value `TASK_STATE_COMPLETED` |
| Notification, from `true` | Channel `slack`, To `#services-watcher`, Subject `Homelab services, daily inspection`, Format `markdown`, Body `{{ input.body.result.task.artifacts.0.parts.0.text }}` |
| Notification, from `false` | Channel `slack`, To `#services-watcher`, Subject `The services inspection did not finish`, Format `markdown`, Body `State: {{ input.body.result.task.status.state }}` and, on the next line, `{{ input.body.result.task.status.message.parts.0.text }}` |

The HTTP card's body (`<turn-options>` and the models: [[Tasker - Call an agent from a workflow#1. Find the agent's options]]):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "SendMessage",
  "params": {
    "message": {
      "messageId": "tasker-{{ input.at }}",
      "role": "ROLE_USER",
      "parts": [
        {
          "text": "Inspect every homelab service over the last 24 hours and write the report in Markdown.\n\nAsk the observation agent for each service's health: pods ready or not, restarts, error and warning logs (a count and one example message each), HTTP error rates and latency. Ask the security agent for anything suspicious over the same period: failed sign-ins, denied requests, unexpected traffic.\n\nWrite:\n1. A first line with the overall status: ✅ healthy, ⚠️ needs attention or 🔴 broken.\n2. \"## Needs attention\": each service with a problem, what happened, since when, and what to do. Write \"Nothing\" when there is none.\n3. \"## Services\": one bullet per service, on one line: its name, a status emoji, restarts, errors, warnings.\n4. \"## Agents consulted\": the agents you asked and what each one checked.\n\nUse bullet lists, not tables. Report only what the tools return; when a check fails, say which one and why. Do not ask me questions: decide and go on."
        }
      ],
      "metadata": {
        "<turn-options>/autoApprove": true,
        "<turn-options>/model": "qwen3-14b"
      }
    }
  }
}
```

3. **Save**, then **Run** once.
4. Check: within ten minutes, the report is in `#services-watcher`; the run's steps are all `SUCCEEDED`.

## 3. Servers watcher: Prometheus's numbers
1. **Workflows** → **New workflow**, name it `Servers watcher`.
2. Add the cards, each connected to the next:

| Card | Fields |
|---|---|
| Trigger | Start `schedule`, Cron `5 8 * * *`, Timezone yours |
| HTTP call | Method `POST`, URL `http://kube-prometheus-stack-prometheus.monitoring.svc:9090/api/v1/query`, Headers `Content-Type` = `application/x-www-form-urlencoded`, Timeout `30`, Body: the query below |
| Code | Script below, Timeout `10` |
| Notification | Channel `slack`, To `#servers-watcher`, Subject `Homelab servers, daily report`, Format `markdown`, Body `{{ input }}` |

The HTTP card's body: one query, each measure named by a `measure` label. A form body: no `+`, `&`, `;` or `%` in it.

```text
query=label_replace(100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))), "measure", "cpu_now", "", "")
or label_replace(100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[24h]))), "measure", "cpu_avg_24h", "", "")
or label_replace(max_over_time((100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))))[24h:5m]), "measure", "cpu_max_24h", "", "")
or label_replace(max(node_load15), "measure", "load_15m", "", "")
or label_replace(100 * (1 - sum(node_memory_MemAvailable_bytes) / sum(node_memory_MemTotal_bytes)), "measure", "memory_now", "", "")
or label_replace(max_over_time((100 * (1 - sum(node_memory_MemAvailable_bytes) / sum(node_memory_MemTotal_bytes)))[24h:5m]), "measure", "memory_max_24h", "", "")
or label_replace(max(node_hwmon_temp_celsius * on(chip, sensor) group_left(label) node_hwmon_sensor_label{label=~"Package.*|Tctl|Tdie"}), "measure", "temperature_now", "", "")
or label_replace(max_over_time((max(node_hwmon_temp_celsius * on(chip, sensor) group_left(label) node_hwmon_sensor_label{label=~"Package.*|Tctl|Tdie"}))[24h:5m]), "measure", "temperature_max_24h", "", "")
or label_replace(max(time() - node_boot_time_seconds) / 86400, "measure", "uptime_days", "", "")
or label_replace(100 * (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes), "measure", "disk_used_percent", "", "")
or label_replace(node_filesystem_avail_bytes / 1e9, "measure", "disk_free_gb", "", "")
or label_replace((node_filesystem_avail_bytes / -deriv(node_filesystem_avail_bytes[6h]) / 86400) > 0, "measure", "disk_full_in_days", "", "")
or label_replace(sum(rate(node_network_receive_bytes_total{device!~"lo|veth.*|cni0|flannel.*|internal0|tailscale.*"}[24h])) * 8 / 1e6, "measure", "network_in_mbps_24h", "", "")
or label_replace(sum(rate(node_network_transmit_bytes_total{device!~"lo|veth.*|cni0|flannel.*|internal0|tailscale.*"}[24h])) * 8 / 1e6, "measure", "network_out_mbps_24h", "", "")
or label_replace(sum(increase(node_network_receive_bytes_total{device!~"lo|veth.*|cni0|flannel.*|internal0|tailscale.*"}[24h])) / 1e9, "measure", "network_in_gb_24h", "", "")
or label_replace(sum(increase(node_network_transmit_bytes_total{device!~"lo|veth.*|cni0|flannel.*|internal0|tailscale.*"}[24h])) / 1e9, "measure", "network_out_gb_24h", "", "")
or label_replace(max(last_over_time(internet_download_mbps[3h])), "measure", "internet_download_mbps", "", "")
or label_replace(max(avg_over_time(internet_download_mbps[24h])), "measure", "internet_download_mbps_avg_24h", "", "")
or label_replace(max(last_over_time(internet_upload_mbps[3h])), "measure", "internet_upload_mbps", "", "")
or label_replace(max(last_over_time(internet_ping_ms[3h])), "measure", "internet_ping_ms", "", "")
or label_replace(max(last_over_time(internet_jitter_ms[3h])), "measure", "internet_jitter_ms", "", "")
```

The Code card's script: it turns the answer into the report, and lists what crosses a limit (CPU or memory at 90 %, 80 °C, a disk at 85 %, an internet download under half its day's average).

```python
measures = {}
for series in input["body"]["data"]["result"]:
    labels = series["metric"]
    measures.setdefault(labels["measure"], {})[labels.get("mountpoint", "")] = float(series["value"][1])


def one(name):
    return measures.get(name, {}).get("")


def shown(value, unit, digits=0):
    return "n/a" if value is None else f"{value:.{digits}f}{unit}"


limits = [
    ("CPU peak", one("cpu_max_24h"), 90, " %"),
    ("Memory peak", one("memory_max_24h"), 90, " %"),
    ("CPU temperature peak", one("temperature_max_24h"), 80, " °C"),
]
limits += [(f"Disk {mount}", used, 85, " %") for mount, used in measures.get("disk_used_percent", {}).items()]
alerts = [f"- ⚠️ {name} at {value:.0f}{unit} (limit {limit}{unit})" for name, value, limit, unit in limits if value is not None and value >= limit]
download, usual = one("internet_download_mbps"), one("internet_download_mbps_avg_24h")
if download is not None and usual and download < usual / 2:
    alerts.append(f"- ⚠️ Internet download at {download:.0f} Mbit/s, below half its 24 h average ({usual:.0f})")

free = measures.get("disk_free_gb", {})
full = measures.get("disk_full_in_days", {})
disks = [
    f"- `{mount}`: {used:.0f} % used, {shown(free.get(mount), ' GB')} free"
    + (f", full in about {full[mount]:.0f} days" if mount in full else "")
    for mount, used in sorted(measures.get("disk_used_percent", {}).items())
]

result = "\n".join([
    "**Status**",
    *(alerts or ["- ✅ Everything is within its limits"]),
    "",
    "**CPU and memory**",
    f"- CPU: {shown(one('cpu_now'), ' %')} now, {shown(one('cpu_avg_24h'), ' %')} on average and {shown(one('cpu_max_24h'), ' %')} at peak over 24 h",
    f"- Load (15 min): {shown(one('load_15m'), '', 2)}",
    f"- Memory: {shown(one('memory_now'), ' %')} now, {shown(one('memory_max_24h'), ' %')} at peak over 24 h",
    f"- CPU temperature: {shown(one('temperature_now'), ' °C')} now, {shown(one('temperature_max_24h'), ' °C')} at peak over 24 h",
    f"- Uptime: {shown(one('uptime_days'), ' days', 1)}",
    "",
    "**Disks**",
    *(disks or ["- n/a"]),
    "",
    "**Network over 24 h**",
    f"- In: {shown(one('network_in_gb_24h'), ' GB', 1)} ({shown(one('network_in_mbps_24h'), ' Mbit/s', 2)} on average)",
    f"- Out: {shown(one('network_out_gb_24h'), ' GB', 1)} ({shown(one('network_out_mbps_24h'), ' Mbit/s', 2)} on average)",
    "",
    "**Internet, last speed test**",
    f"- Download {shown(download, ' Mbit/s')} (24 h average {shown(usual, ' Mbit/s')}), upload {shown(one('internet_upload_mbps'), ' Mbit/s')}",
    f"- Ping {shown(one('internet_ping_ms'), ' ms', 1)}, jitter {shown(one('internet_jitter_ms'), ' ms', 1)}",
])
```

3. **Save**, then **Run** once.
4. Check: the report is in `#servers-watcher`; a measure Prometheus doesn't have shows `n/a`.

## Change it
- Another hour or rhythm: the Trigger's cron (`0 */6 * * *`: every six hours).
- Another limit: its number in the script's `limits`.
- Another measure: one more `or label_replace(<PromQL>, "measure", "<name>", "", "")` line in the query, and a line for `<name>` in the script.

## If it goes wrong
- The HTTP call answers `400`: the query doesn't parse; paste it in Grafana's Explore to see where.
- The HTTP call can't connect: check the address, `kubectl --context homelab -n apps get svc agent-supervisor` and `kubectl --context homelab -n monitoring get svc kube-prometheus-stack-prometheus`.
- The agent answers `401` or `403`: the URL must end in `.svc` for the call to carry tasker-service's token, and its client must hold the agent's role (`client.roles` in homelab-infra's `gitops/values.yaml`).
- Nothing in Slack: the app isn't in the channel, or the notification failed; open it in **Events**.
- The services report says a check failed: the agent couldn't reach a tool; ask it again by hand in the chat to see which.

## Why it works
- [[Tasker - Call an agent from a workflow]] — the request and how the answer is read.
- [[Tasker access and cards]] — cards, placeholders, and what the service can reach.
- [[Notification service delivery]] — how the notification reaches Slack.
