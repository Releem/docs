---
id: ebpf-query-collection
slug: /recommendations/query-optimization/ebpf-query-collection
title: "eBPF Query Collection"
---

# eBPF Query Collection

eBPF query collection lets the Releem Agent see every statement that MySQL or MariaDB executes, including the server-side prepared statements that `performance_schema` does not report. The agent reads the MySQL protocol at the operating system level with eBPF, a safe, sandboxed tracing technology built into the Linux kernel. Nothing is installed in or changed on the database server.

The feature is optional and off by default. When it is off, or when the host does not meet the requirements, the agent collects queries from `performance_schema` as before.

## Why use it

### Prepared statements in Query Analytics

Applications that use server-side prepared statements (PDO with `PDO::ATTR_EMULATE_PREPARES` set to `false`, JDBC with `useServerPrepStmts=true`, Go `database/sql`, many ORMs and drivers) execute queries with the binary `COM_STMT_EXECUTE` command. MySQL 8.0, 8.4 and MariaDB do not record these executions in `events_statements_summary_by_digest`, so they are missing from Query Analytics and from Query Optimization. See [Prepared Statements and Query Analytics](/recommendations/query-optimization/prepared-statements).

With eBPF query collection:

- **Prepared statements appear in Query Analytics** with their call count, total and average time, and errors.
- **Every query has an example.** The example is the slowest execution of the hour, with its parameter values, so it can be explained and optimized.
- **Query Optimization covers the whole workload**, not only the statements sent as plain text.
- **No application changes are needed.** You do not have to switch the application to client-side (emulated) prepared statements.

### Exact counts

In our tests, the counts collected with eBPF matched the number of executions exactly: on 12 servers with MySQL 8.0 and 8.4 and MariaDB 10.5 to 11.8, over TCP, TLS and Unix sockets, and on a load-test server at more than 200,000 statements per second.

## Requirements

eBPF query collection starts only when all of the following are true:

| Requirement | Details |
|---|---|
| Operating system | Linux on x86-64 (amd64) or arm64 |
| Kernel | 5.8 or later, with BTF (`/sys/kernel/btf/vmlinux` exists). Debian 11+, Ubuntu 22.04+ and RHEL, Rocky Linux and AlmaLinux 9+ meet this requirement. |
| Agent privileges | The Releem Agent runs as root (the default for the systemd service) or with the `CAP_BPF` and `CAP_PERFMON` capabilities |
| Database location | The agent and the database run on the same host (`instance_type="local"`). The database can run directly on the host or in a container on that host. |
| Database version | MySQL or Percona Server 5.7 and later, MariaDB 10.4 and later |

Managed databases such as Amazon RDS, Azure Database for MySQL and Google Cloud SQL are not supported because the agent cannot run on the database host.

If any requirement is not met, the agent writes the reason to its log and continues with `performance_schema`. Nothing breaks.

## Enable eBPF query collection

1. Add the following line to `/opt/releem/releem.conf`:
   ```bash
   ebpf_query_collection=true
   ```
2. If your applications connect to the database over TLS, also add the following line. See [Performance overhead](#performance-overhead) for its cost.
   ```bash
   ebpf_tls=true
   ```
3. Restart the Releem Agent:
   ```bash
   systemctl restart releem-agent
   ```
4. Check the agent log:
   ```bash
   journalctl -u releem-agent | grep "Query collection"
   ```
   When eBPF collection is running, the log contains:
   ```
   Query collection: eBPF tracer attached to mysqld pid 12345
   Query collection: TLS connections are parsed through /usr/lib/x86_64-linux-gnu/libssl.so.3
   ```
   When the host does not meet the requirements, the log explains why. For example:
   ```
   Query collection: eBPF is not available (kernel BTF is not available (/sys/kernel/btf/vmlinux): ...); using performance_schema
   ```

Prepared statements appear in Query Analytics within a few minutes. Their examples arrive with the next hourly query collection.

### Disable eBPF query collection

Set `ebpf_query_collection=false` in `/opt/releem/releem.conf`, or remove the line, then restart the agent with `systemctl restart releem-agent`. The agent detaches from the database server immediately.

## Performance overhead

eBPF collection adds no queries to the database apart from occasional `performance_schema` lookups. Its cost is CPU time spent in the kernel each time the database server reads a request or writes a response. That time is charged to the database server's threads. The agent itself does the parsing and aggregation in a separate process.

The cost is a fixed amount of CPU time per statement, whatever the statement does. A long statement and a short one cost the same, so the overhead is given below in microseconds per statement and in CPU cores at a given number of statements per second.

### Cost per statement

| Connections | Database server CPU | Releem Agent CPU | Total |
|---|---|---|---|
| Plain TCP and Unix socket | 9 to 16 µs | 0.3 to 1.6 µs | 10 to 18 µs |
| TLS, `ebpf_tls=false` | 7 to 13 µs | about 0.1 µs | 7 to 13 µs |
| TLS, `ebpf_tls=true` | 64 to 69 µs | 1.1 to 1.7 µs | 65 to 71 µs |

On a server with spare CPU, each statement also finishes later by about the same time: 10 to 18 µs for plain connections and 65 to 71 µs for TLS with `ebpf_tls=true`.

The TLS cost depends on the CPU and virtualization. The values above were measured on a virtual machine. On a bare-metal server with a recent CPU (AMD Ryzen 7), a TLS statement added about 25 µs.

Other processes on the host pay about 0.2 µs more per read or write system call (550 ns to 755 ns in our test), because the eBPF programs run on every such call and exit at once for processes other than the database server.

### CPU at a given load

Added CPU, in cores, for the database server and the Releem Agent together. 1.0 means one fully busy CPU core.

| Statements per second | Plain TCP and Unix socket | TLS, `ebpf_tls=false` | TLS, `ebpf_tls=true` |
|---|---|---|---|
| 100 | 0.001 to 0.002 | 0.001 | 0.007 |
| 500 | 0.005 to 0.009 | 0.004 to 0.007 | 0.03 to 0.04 |
| 1,000 | 0.01 to 0.02 | 0.007 to 0.013 | 0.07 |
| 5,000 | 0.05 to 0.09 | 0.04 to 0.07 | 0.33 to 0.36 |
| 10,000 | 0.10 to 0.18 | 0.07 to 0.13 | 0.65 to 0.71 |
| 15,000 | 0.15 to 0.27 | 0.11 to 0.20 | 0.98 to 1.07 |
| 20,000 | 0.20 to 0.36 | 0.14 to 0.26 | 1.30 to 1.42 |
| 25,000 | 0.25 to 0.45 | 0.18 to 0.33 | 1.63 to 1.78 |
| 50,000 | 0.50 to 0.90 | 0.35 to 0.65 | 3.25 to 3.55 |

To get the share of the whole server, divide by the number of CPU cores. For example, 10,000 plain statements per second on an 8-core server add 0.10 to 0.18 cores, or 1.3% to 2.3% of the server's CPU.

Count only the statements of each kind. With mixed traffic, add the plain and TLS parts. On a bare-metal server, the TLS values with `ebpf_tls=true` are about 2.5 times lower.

The Releem Agent also uses 85 to 110 MB of memory (RSS) with eBPF collection, compared with 50 to 70 MB without it.

### Measured server load

We measured the overhead with MySQL 8.4 on a 32-vCPU virtual machine (KVM, Intel Haswell, Linux 6.12). The benchmark was the worst case: sysbench on the same host and very short statements. sysbench used the CPU that the database server did not, so the server was fully loaded in every benchmark. The database server got 22 to 24 cores and could not get more. That is why it executed fewer statements per second with eBPF collection. The throughput change applies only to a CPU-bound server. On a server with spare CPU, throughput does not change, and each statement takes the added time per statement longer.

The table shows the last series. Each value is the average of two runs without eBPF and two runs with it, interleaved. Two earlier series gave the same results within the ranges above. Their accuracy runs lost no events, and the counts matched the server's own counters exactly.

| Benchmark | Statements per second | Throughput change | Throughput change, all series | Database server CPU, cores | Database server CPU per statement | p95 latency | Releem Agent CPU, cores |
|---|---|---|---|---|---|---|---|
| Prepared point selects, TCP, 64 threads | 261,000 → 235,000 | -10.1% | -9% to -16% | 23.1 → 22.9 | 88 → 97 µs (+9) | 0.43 → 0.49 ms | 0.28 |
| Plain-text point selects, TCP, 64 threads | 203,000 → 184,000 | -9.4% | -9% to -15% | 24.8 → 24.5 | 122 → 133 µs (+11) | 0.52 → 0.60 ms | 0.13 |
| Prepared point selects, Unix socket, 64 threads | 312,000 → 265,000 | -15.0% | -12% to -15% | 23.8 → 23.2 | 76 → 87 µs (+11) | 0.37 → 0.42 ms | 0.33 |
| Prepared point selects, TCP, 512 threads | 226,000 → 203,000 | -10.0% | -9% to -10% | 23.0 → 22.4 | 102 → 111 µs (+9) | 4.3 → 5.0 ms | 0.06 |
| OLTP read/write mix, TCP, 64 threads | 131,000 → 122,000 | -7.0% | -4% to -9% | 22.8 → 22.9 | 174 → 188 µs (+14) | 14.3 → 15.6 ms | 0.19 |
| TLS prepared point selects, `ebpf_tls=false` | 193,000 → 180,000 | -6.5% | -6% to -7% | 22.5 → 22.3 | 117 → 124 µs (+7) | 0.57 → 0.62 ms | 0.01 |
| TLS prepared point selects, `ebpf_tls=true` | 193,000 → 133,000 | -30.9% | -29% to -32% | 22.5 → 24.3 | 117 → 182 µs (+66) | 0.57 → 0.82 ms | 0.15 |
| TLS OLTP read/write mix, `ebpf_tls=false` | 110,000 → 102,000 | -7.0% | -6% to -8% (one series) | 22.2 → 22.0 | 203 → 216 µs (+13) | 17.0 → 18.0 ms | 0.01 |
| TLS OLTP read/write mix, `ebpf_tls=true` | 110,000 → 88,000 | -20.1% | -19% to -22% | 22.2 → 23.8 | 203 → 272 µs (+69) | 17.0 → 22.1 ms | 0.14 |

In each pair, the first value is without eBPF collection and the second is with it. Throughput change is for the last series; the next column gives the range over the individual runs of all three series (two series for TLS), each compared with the average of the runs without eBPF in the same series. Database server CPU per statement is the CPU time of the database server divided by the number of statements. With `ebpf_tls=false`, the agent does not parse TLS connections, so its own CPU stays near zero on TLS traffic.

The p95 latency grew more than the CPU per statement because the server was CPU-bound and statements waited for a free core. On a server with spare CPU, latency grows only by the time per statement.

### TLS connections

TLS connections are encrypted when they pass through the kernel, so the agent reads them inside the OpenSSL library that the database server uses. This needs `ebpf_tls=true` and costs more than plain connections, as the tables above show. The cost applies only to TLS connections of the database server. Plain connections and other processes that use the same OpenSSL library are not affected.

If most of your traffic uses TLS and the server is short of CPU, enable `ebpf_query_collection` first and add `ebpf_tls=true` after checking the server's CPU headroom against the table above. Without `ebpf_tls`, TLS connections are not parsed, and their queries are reported from `performance_schema` as before.

## Data and security

- The agent sends the same kind of data as with `performance_schema`: normalized query text, counters, timings and query examples. Query examples contain the parameter values of one execution, like the examples that `performance_schema` provides.
- The kernel verifies the eBPF programs before it loads them. The programs only read data, and only from the database server process.
- The agent needs `SELECT` on several `performance_schema` tables to resolve prepared statements that were prepared before the agent started. The Releem installer grants them.

## Limitations

- Compressed client connections (`--compress`, `zstd`) are not parsed.
- TLS is supported when the database server uses a shared OpenSSL library (1.0.2, 1.1 or 3.x). This covers distribution, MySQL Community and Percona packages. TLS with OpenSSL linked into the server binary, wolfSSL (bundled with some MariaDB builds) or BoringSSL is not parsed.
- After the agent restarts, eBPF counters start from zero. Releem accounts for the restart when it calculates rates.
- SQL-level `PREPARE` and `EXECUTE` statements are reported as regular queries.
