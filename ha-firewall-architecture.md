# Firewall HA: Notes on Getting Failover Right

I wrote this up because I keep running into the same problem across different environments — someone configures HA, sees the green "synchronized" status, and assumes the job is done. Then six months later there's an actual failure and it doesn't behave the way anyone expected. This is what I've learned about closing that gap, mostly on Palo Alto pairs.

## Active/Standby or Active/Active — how I actually decide

It's tempting to just pick whichever the vendor recommends by default, but the real question is: can this environment tolerate asymmetric routing?

If the answer is no — think financial services links, anything compliance-heavy — go Active/Standby. It's boring, and that's the point. One unit is active, the other sits idle ready to take over, and there's no risk of return traffic taking a different path than the outbound flow.

Active/Active is worth the extra complexity when you actually need both units passing traffic — better hardware utilization, but now you're managing session sync tuning and floating IPs, and asymmetric routing becomes a real risk instead of a non-issue. I've run both. Active/Standby is what I reach for by default unless there's a specific reason not to.

## The two links that actually matter

There are two connections between the pair, and mixing them up is a common source of confusion:

- **HA1 (control link)** — this is the heartbeat. It's how each unit knows the other is alive.
- **HA2 (data link)** — this is session state sync. It's the reason a failover doesn't just drop every active connection.

Rough picture of the setup:

```
   ISP-A                              ISP-B
     |                                  |
 [Firewall 1] === HA1 (heartbeat) === [Firewall 2]
 (active)     === HA2 (session sync) === (standby)
     |                                  |
      \________  Core Switch  ________/
                     |
              Internal network
```

Also worth setting up: path/link monitoring so a failure *downstream* of the firewall (an upstream ISP link going down, for example) also triggers failover — not just a dead firewall unit.

## Testing it properly — the part everyone skips

"Unplug the cable and see what happens" is a start, but it only tests one failure mode. The ones I actually run through:

1. Kill only the control link (HA1) — confirm you don't get split-brain, where both units decide they're active at the same time
2. Kill only the data link (HA2) — confirm sessions degrade instead of silently dropping
3. Power off the active unit entirely — and actually time the failover against whatever SLA you're working to, don't assume
4. Simulate a downstream path failure, not just a firewall failure — this is the one most setups miss
5. Run a long-lived session (a file transfer works well) plus a continuous ping through the failover, so you get a real number for packet loss instead of a guess

## Things that have actually bitten people

- Control link drops, gets misread as a full peer failure, both units go active — split-brain, and it's a mess to untangle in production
- In Active/Active, return traffic takes a different path than it went out, firewall sees it as invalid, drops it
- Session table sync falls behind under real load even though it looked fine in a quiet test window — this one only shows up under production traffic, not test traffic
- Firmware upgrades change failover timing behavior in ways that don't always make it into the release notes — re-test after every upgrade, don't assume last quarter's numbers still hold

## Bottom line

HA that's never been tested isn't HA, it's a config file you're hoping works. The test matters more than the configuration.
