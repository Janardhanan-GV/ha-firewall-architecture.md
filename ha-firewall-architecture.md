# Firewall HA — what actually breaks it

At every place I've worked, HA gets set up once and nobody touches it again. The dashboard shows "synchronized," everyone assumes it's fine. But "synchronized" just means the two firewalls agree on their current state right now. It doesn't tell you what happens when one of them actually fails.

## Active/Standby vs Active/Active — how I choose

I usually go with Active/Standby, even though one firewall just sits idle. Here's why: in Active/Active, traffic can leave through one firewall and come back through the other. The firewall sees that returning traffic as unfamiliar and blocks it. That's a real problem to debug at 2am when only some users are affected.

Active/Active is worth it when you truly need both firewalls handling traffic, not just one sitting as backup. But it comes with more setup work — session syncing, floating IPs, extra care with routing. For anything connected to financial systems, I stick with Active/Standby. Simpler is safer there.

## HA1 and HA2 — two links, two jobs

There are two connections between the pair of firewalls, and people often confuse them:

- **HA1** is the heartbeat. It just answers one question: is the other firewall alive?
- **HA2** carries the session data. This is what lets a failover happen without dropping every active connection.

If HA1 goes down and both firewalls think the other one died, they can both try to become "active" at the same time. That's called split-brain, and it's messy to fix once it happens live.

A simple layout looks like this:

```
ISP-A --- Firewall 1 (active) ===HA1/HA2=== Firewall 2 (standby) --- ISP-B
                |                                    |
                +--------------- Core switch ---------+
                                 |
                            Internal network
```

One more thing worth setting up: path monitoring. I've seen cases where both firewalls were perfectly healthy, but an internet link upstream went down — and nothing failed over, because only the firewall's own health was being checked, not the path beyond it.

## How I actually test it

Just unplugging a cable and watching doesn't tell you much. Here's what I check instead:

1. Disconnect only HA1 (not the whole firewall) — check whether split-brain happens
2. Disconnect only HA2 — check whether sessions drop or just slow down
3. Power off the active firewall completely — and actually time the failover against the SLA target, don't just assume it's fast enough
4. Simulate a failure on the path beyond the firewall, not the firewall itself — this is the one most people forget to test
5. Run a long file transfer and a steady ping through the whole failover — this gives you a real number for how much was lost, instead of a guess

## Common problems I've run into

- **Firmware updates change failover speed** sometimes, and it's not always mentioned clearly in the release notes. So numbers you tested last quarter might not hold true after an update.
- **Session syncing can fall behind under real traffic**, even if it looked fine during a quiet test. That's the tricky part about testing HA — a test never fully matches real production load.

None of this is complicated. It really just comes down to one thing: is your HA setup something you've actually made fail on purpose and watched recover, or is it just a config you're hoping works?
