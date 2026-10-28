A nightly report job eats memory until everything else on the host stalls. You don't want to kill it, because the report still has to run. You want it to slow down while the rest of the box catches its breath, and then go back to normal on its own.

## 1. Write the policy, in dry-run

`/etc/sentry-v2/policies.d/50-batch-memory.toml`:

```toml
[[policy]]
name = "batch-memory-throttle"
mode = "dry-run"
cooldown = "15m"

[policy.when]
signal = "psi"
resource = "memory"
kind = "full"
threshold = "300ms/2s"     # all its tasks stalled at once for 300ms of a 2s window
sustained = "10s"          # ...for ten seconds running
cgroups = ["system.slice/batch-*.service"]

[[policy.do]]
action = "throttle"
memory_high = "80%"        # of what the job is using when it fires
cpu_weight = 50
duration = "5m"

[[policy.do]]
action = "notify"
```

Check that it fires the way you think it does, without waiting for a bad night:

```console
# sentry-v2ctl policy validate
# echo '{"kind": "psi", "cgroup": "system.slice/batch-report.service", "resource": "memory", "pressure": "full",
         "avg10": 22.5, "avg60": 9.1, "avg300": 2.0, "total_us": 1, "triggered": true,
         "stall_us": 300000, "window_us": 2000000}' > /tmp/psi.json
# sentry-v2ctl policy test --event /tmp/psi.json
POLICY                 TARGET                             ACTION    PARAMS                                       MODE
batch-memory-throttle  system.slice/batch-report.service  throttle  memory_high=80% cpu_weight=50 duration=5m0s  dry-run
batch-memory-throttle  system.slice/batch-report.service  notify                                                 dry-run
# systemctl reload sentry-v2
```

## 2. Leave it a few nights

Every time it would have acted, there's a record marked `dry_run`:

```console
# sentry-v2ctl actions
```

If it fires on nights nobody noticed a problem, raise the threshold or `sustained`. If it never fires on nights people complained, lower them. [Policies](https://github.com/jamesconwaydev/sentry-v2/blob/main/docs/policies.md#thresholds-you-can-start-from) has starting points for memory, I/O and CPU.

## 3. Switch it on

Enforcing takes two switches, on purpose. Set the daemon's in `/etc/sentry-v2/sentry-v2.toml`:

```toml
[daemon]
mode = "enforce"
```

and the policy's own `mode = "enforce"` in `50-batch-memory.toml`. The other policies stay in dry-run until you flip theirs too.

```console
# sentry-v2ctl policy validate
# systemctl reload sentry-v2
```

## 4. When it acts

```console
# sentry-v2ctl actions                 # what's active and when it expires
# sentry-v2ctl rollback <ID>           # put one back now
# sentry-v2ctl pause                   # everything to dry-run until resume or a restart
```

The throttle sets `MemoryHigh` and `CPUWeight` at runtime only, and puts the old values back after five minutes, when the daemon stops, or after a crash. If you change one of them by hand in the meantime, yours stays. If the same job needs three actions inside half an hour, Sentry-v2 stops acting on it and waits for `sentry-v2ctl ack batch-report.service`, because by then it's a capacity problem, not a bad night.

## See also

- [Actions and safety](https://github.com/jamesconwaydev/sentry-v2/blob/main/docs/actions-and-safety.md): limits, the circuit breaker and crash recovery.
