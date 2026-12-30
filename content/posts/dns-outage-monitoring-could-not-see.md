---
title: "I turned off DNS, and my alerts went quiet"
date: 2026-12-30T13:21:00+08:00
draft: false
tags: ["sre", "kubernetes", "prometheus"]
summary: "I broke DNS in my own cluster to test my alerts. Every check failed for 8 minutes, and no alert was delivered. Here is why, and how I fixed it."
---

I run a small public tool, [check.ardisujaya.id](https://check.ardisujaya.id), that checks a site's DNS, certificate and website when it isn't working. The tool is simple on purpose. I built it to practise running something like a production service, and that includes breaking it.

## The issue

I turned off DNS inside the Kubernetes cluster for 8 minutes. This first test ran on my laptop, before the site was public.

Every check failed, which I expected. But no alert was delivered during the outage, and the dashboard showed a gap instead of failures. A gap looks like "nothing happened".

## Why it happens

The alert rules were correct. The path from the data to the alert was not, because Prometheus used DNS names in two places:

- **To find the monitor.** Without DNS, it stopped collecting the numbers. The monitor kept counting failures, but nobody read them.
- **To find Alertmanager.** One alert, `MonitorDown`, did fire inside Prometheus. It had nowhere to go.

So the outage also blinded the tools that were meant to detect it.

## The solution

Let Prometheus get pod addresses from the Kubernetes API, which works without the cluster's DNS.

Before:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets: [alertmanager:9093]
```

After:

```yaml
alerting:
  alertmanagers:
    - kubernetes_sd_configs:
        - role: pod
          namespaces: {names: [monitoring]}
      relabel_configs:
        - source_labels: [__meta_kubernetes_pod_label_app]
          regex: alertmanager
          action: keep
```

I changed the scrape targets the same way. Prometheus also needs a service account that can `get`, `list` and `watch` pods in those namespaces.

## Did it work?

I repeated the same outage, then ran a 6-minute one on the public server.

| | First test | Second test | Public server |
|---|---|---|---|
| DNS off for | 8 min | 8 min | 6 min |
| Alerts delivered during the outage | 0 | 2 | 2 |
| Main alert fired after | Never | 4 min 28 s | 5 min 8 s |

In the first two tests, "delivered" means the alert reached Alertmanager. On the public server, both alerts also reached my Telegram while DNS was still off. I requested the site and its dashboard about once a second during that outage, and none of those requests failed.

Each repeat also found something new:

- Grafana found Prometheus by name too, so the dashboard was empty in the second test. Prometheus now has a fixed address.
- The Cloudflare tunnel found the website by name. I noticed this while planning the public test, and fixed it first. Otherwise the test would have taken the whole site down.
- Two graphs kept drawing old values during the last outage. I have fixed them, but not tested them in another outage yet.

## What is still weak

Everything runs on one machine. If it dies, the alerts die with it. Only a check on GitHub, about every 15 minutes, would notice.

## Next time

- **Monitoring must not depend on the thing it watches.** Look for DNS names in your Prometheus, Grafana and alerting config.
- **Give missing data its own alert.** `MonitorDown` was the only one that noticed the first outage while it lasted.
- **Repeat the test after the fix.**

More detail: [the full postmortem](https://github.com/ardisujaya/sre-lab/blob/main/docs/postmortems/2026-12-29-dns-outage.md), [the code](https://github.com/ardisujaya/sre-lab) and [the live dashboard](https://status.ardisujaya.id).
