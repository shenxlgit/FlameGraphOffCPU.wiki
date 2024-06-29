# Linux Perf Off-CPU Time Flame Graph
I tried using the steps from https://www.brendangregg.com/blog/2015-02-26/linux-perf-off-cpu-flame-graph.html , but encountered some issues. Here, I used the following steps to sucessfully perform perf analysis on a single thread and genrate an off-cpu flame graph.

1. run perf record to generate perf.data and run perf scrpt to decode into stacks

```bash
# assume TID is 123456
sudo sysctl -w kernel.sched_schedstats=1
sudo perf record -e sched:sched_stat_iowait --filter 'pid == 123456' -e sched:sched_stat_sleep --filter 'pid == 123456' -e sched:sched_switch --filter 'prev_pid == 123456 || next_pid == 123456' -a -g -o perf.data
sudo perf script > perf-script.data
```

2. use my awk to transform stacks to what flamegraph needed, it trans time delay to stacks count.
```bash
./FlameGraphOffCPU/merge_sched_stack.awk ./perf-script.data | \
./FlameGraphOffCPU/normalize_stack.awk | \
./FlameGraphOffCPU/stackcollapse.pl | \
./FlameGraphOffCPU/flamegraph.pl --countname=ms --title="Off-CPU Time Flame Graph" --colors=io > offcpu.svg

```