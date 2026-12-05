# cosmos-kernel-libre

Linux-Libre: the entirely-free kernel — every proprietary blob removed.

Atlas package `com.cosmos.kernel.libre` (`kind: tool`). Select it in Cosmos tty1:

```sh
atlas install libre
sys kernel set libre
```

Traits (scheduler: EEVDF (mainline default); preempt: voluntary (defconfig); tick: mainline default; tcp: BBR (mainline)).
Features: fully deblobbed source, no proprietary firmware or drivers, FSF-endorsed entirely-free kernel.
The config fragment lives in `.config/kernel/libre.config`; metadata in `app/kernel.json`.
