# 🔧 OVTune — OpenVox Tuning Utility

> *Because your OpenVox server deserves better than the JVM defaults.*
>
> *A friendly, ad-hoc tuning tool that actually knows your hardware.*

---

## What Is OVTune?

**OVTune** is a standalone utility that helps you tune **OpenVox Server** and **OpenVoxDB** for your specific hardware and workload. It detects your operating system, CPU count, memory, and server role (CA server, all-in-one, or DB-only), then suggests — or applies — appropriate tuning settings.

Think of it as a "tuning advisor" that reads your `/etc/sysconfig/puppetserver` and `/etc/sysconfig/puppetdb` files, understands Java tuning best practices, and helps you optimize for your fleet size.

### Why Do You Need This?

Out of the box, OpenVox Server runs with conservative defaults suitable for a laptop or small lab. On real hardware with real workloads, those defaults leave performance on the table:

| Symptom | Likely Cause |
|---------|--------------|
| Slow catalog compilation | Too few JRuby instances |
| Long GC pauses | Heap too large or `-Xms ≠ -Xmx` |
| High CPU during runs | Insufficient heap causing GC thrashing |
| PuppetDB timeouts | Connection pool too small |
| Out-of-memory errors | Heap too small for your node count |

OVTune helps you avoid these pitfalls by suggesting settings that fit your machine.

---

## Features

| Feature | What It Does |
|---------|--------------|
| 🖥️ **Hardware detection** | Reads CPU count, RAM, OS family (RHEL/Debian) |
| 🎭 **Role detection** | Guesses if you're a CA server, all-in-one, or DB-only |
| ⚙️ **Current settings read** | Parses `/etc/sysconfig/puppetserver` and `/etc/sysconfig/puppetdb` |
| 💡 **Suggestion mode** | Shows recommended values without changing anything |
| 🔧 **Apply mode** | Writes new settings (with backup) after your confirmation |
| 🗑️ **Cache integration** | Works well with the caching in OpenVox GUI's CA endpoints |
| 📊 **Java-aware** | Applies Java tuning rules of thumb (heap sizing, GC, etc.) |
| 📝 **Documented** | Every option explained — no magic numbers |

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/cvquesty/ovtune.git
cd ovtune

# Make it executable
chmod +x ovtune

# See what OVTune thinks your server should be tuned to
./ovtune --suggest

# If you're happy with the suggestions, apply them
./ovtune --apply
```

> **⚠️ Warning:** `--apply` backs up your existing config files to `*.bak.TIMESTAMP` but you should still have your own backups. We don't want to be the reason you lose your weekend.

---

## Installation

OVTune is designed to run ad-hoc — no installation required. Just copy the script to your server and run it.

### Requirements

- Python 3.8+ (standard on RHEL 8+, Debian 11+, Ubuntu 20.04+)
- Root or sudo access (to read sysconfig files and write new ones)
- OpenVox Server and/or OpenVoxDB installed (for reading current settings)

### Supported Platforms

| OS | Status |
|----|--------|
| RHEL 8, 9, 10 | ✅ Fully tested |
| AlmaLinux 8, 9 | ✅ Fully tested |
| Rocky Linux 8, 9 | ✅ Fully tested |
| Debian 11, 12 | ✅ Should work |
| Ubuntu 22.04, 24.04 | ✅ Should work |

> **Note:** The tuning recommendations are based on JVM and OpenVox Server 8.x behavior. If you're running an older version, some options may not apply.

---

## Usage

```
ovtune [OPTIONS]

Options:
  --suggest     Show recommended tuning settings (read-only)
  --apply       Apply recommended settings (backs up originals)
  --role ROLE   Force a specific role: ca, all-in-one, db-only
  --dry-run     Show what would be changed without writing files
  --help        Show this help message
```

### Examples

**Just look at suggestions:**

```bash
./ovtune --suggest
```

Output:
```
🔍 Detected: RHEL 9.7, 4 CPUs, 16 GiB RAM
🎭 Role: All-in-one server (OpenVox Server + OpenVoxDB)

📋 Current Settings:
  /etc/sysconfig/puppetserver:
    JAVA_ARGS="-Xms1g -Xmx2g"
    (no JRuby tuning set — using defaults)

📈 Suggested Settings:
  /etc/sysconfig/puppetserver:
    JAVA_ARGS="-Xms4g -Xmx4g -Djruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger"
    # (4 GB heap for 4 JRuby instances on 16 GB host)

  /etc/sysconfig/puppetdb:
    JAVA_ARGS="-Xms1g -Xmx2g"
    # (2 GB heap for PuppetDB on 16 GB host)

💡 Run with --apply to write these settings (backups created automatically).
```

**Apply the suggestions:**

```bash
sudo ./ovtune --apply
```

Output:
```
✅ Backed up /etc/sysconfig/puppetserver → /etc/sysconfig/puppetserver.bak.20240324-142300
✅ Backed up /etc/sysconfig/puppetdb → /etc/sysconfig/puppetdb.bak.20240324-142300
✅ Updated /etc/sysconfig/puppetserver
✅ Updated /etc/sysconfig/puppetdb

🔄 Restart services to apply:
   sudo systemctl restart puppetserver
   sudo systemctl restart puppetdb
```

**Force a specific role:**

```bash
./ovtune --suggest --role db-only
```

This is useful if OVTune guesses wrong (e.g., you run a dedicated PuppetDB on a small VM).

---

## What Gets Tuned?

### OpenVox Server (PuppetServer)

| Setting | File | Description |
|---------|------|-------------|
| `JAVA_ARGS` | `/etc/sysconfig/puppetserver` | JVM heap (`-Xms`, `-Xmx`), GC flags |
| `max-active-instances` | `conf.d/puppetserver.conf` | JRuby compiler instances |
| `max-requests-per-instance` | `conf.d/puppetserver.conf` | Requests before JRuby recycle |
| `environment-timeout` | `puppetserver.conf` | How long to cache parsed envs |
| `jruby-compile-mode` | `conf.d/puppetserver.conf` | JIT vs interpreted |

### OpenVoxDB (PuppetDB)

| Setting | File | Description |
|---------|------|-------------|
| `JAVA_ARGS` | `/etc/sysconfig/puppetdb` | JVM heap for PuppetDB |
| `read-timeout` | `conf.d/puppetdb.conf` | HTTP read timeout |
| `command-processing.threads` | `conf.d/puppetdb.conf` | Threads for processing commands |
| `database.conn-max-age` | `conf.d/puppetdb.conf` | Max DB connection age |
| `database.conn-lifetime` | `conf.d/puppetdb.conf` | DB connection lifetime |

### Java Tuning Rules Applied

OVTune applies these Java tuning principles:

1. **Heap sizing**: Start with 2 GB per JRuby instance + 512 MB overhead. Don't exceed 75% of system RAM.

2. **`-Xms = -Xmx`**: Start with full heap. Growing the heap later causes GC thrashing.

3. **G1GC for large heaps**: For heaps > 4 GB, G1GC is usually better than CMS or ParallelGC.

4. **JRuby instances**: Rule of thumb is `(CPU cores - 1)` but capped at 8 for most workloads.

5. **GC logging**: Enable GC logging during tuning to see if you're over- or under-provisioned.

---

## Tuning by Role

### CA Server (Certificate Authority Only)

If you're running a dedicated CA server (no catalog compilation), you need:

- **Minimal JRuby instances**: 1-2 (CA doesn't use JRuby for catalog work)
- **Small heap**: 1-2 GB (CA operations are lightweight)
- **Fast I/O**: CA signing is disk-bound, not CPU-bound

Example:
```bash
JAVA_ARGS="-Xms1g -Xmx2g"
# max-active-instances: 2
```

### All-in-One Server

The most common setup: one server runs OpenVox Server, PuppetDB, and the CA.

- **JRuby instances**: `(CPUs - 1)`, typically 2-4
- **Heap**: 2 GB × JRuby instances + 1 GB for PuppetDB
- **Monitor**: Watch for GC pauses > 1 second

Example (4 CPU, 16 GB RAM):
```bash
JAVA_ARGS="-Xms4g -Xmx4g"
# max-active-instances: 3
```

### Dedicated Compile Server

For large fleets, you may have separate compile masters:

- **Max JRuby instances**: As many as fit in RAM (8+)
- **Heap**: 12+ GB
- **Consider**: Offloading PuppetDB to its own host

---

## Hardware Detection

OVTune reads:

| What | How |
|------|-----|
| **OS family** | `/etc/os-release` or `/etc/redhat-release` |
| **CPU count** | `/proc/cpuinfo` or `os.cpu_count()` |
| **Total RAM** | `/proc/meminfo` or `psutil.virtual_memory()` |
| **Role hint** | Checks for `/etc/puppetlabs/puppetdb` dir, running services |

If detection is wrong, use `--role` to override.

---

## Files Modified

When you run `--apply`, OVTune may update:

| File | Purpose |
|------|---------|
| `/etc/sysconfig/puppetserver` | JVM args, heap, Java options |
| `/etc/sysconfig/puppetdb` | JVM args for PuppetDB |
| `/etc/puppetlabs/puppetserver/conf.d/puppetserver.conf` | JRuby tuning (HOCON) |
| `/etc/puppetlabs/puppetdb/conf.d/puppetdb.conf` | DB tuning (HOCON) |

**Backups**: Original files are saved as `filename.bak.YYYYMMDD-HHMMSS`.

---

## Java Tuning Deep Dive

OpenVox Server and PuppetDB are Java applications. Here are the key tuning knobs:

### Heap Sizing

```
-Xms4g -Xmx4g
```

- `-Xms`: Initial heap size (start here)
- `-Xmx`: Maximum heap size (don't exceed)

**Rule**: Set both equal. Let the JVM use the full heap from startup.

### JRuby Instances

```hocon
jruby-puppet: {
    max-active-instances: 4
}
```

Each JRuby instance compiles catalogs independently. More = more concurrency but more memory.

### Garbage Collection

For heaps > 4 GB, use G1GC:

```
-XX:+UseG1GC -XX:MaxGCPauseMillis=200
```

For smaller heaps, the default ParallelGC is fine.

### Monitoring

Enable GC logging to see if your heap is right:

```
-Xloggc:/var/log/puppetserver/gc.log
-XX:+PrintGCDetails
-XX:+PrintGCDateStamps
```

Or use the PuppetServer metrics endpoint:

```bash
curl -k https://localhost:8140/status/v1/services?level=debug
```

---

## Troubleshooting

### "Permission denied" when running --apply

Run with `sudo`:

```bash
sudo ./ovtune --apply
```

### "Cannot find /etc/sysconfig/puppetserver"

You're probably on Debian/Ubuntu. Try:

```bash
./ovtune --suggest
# (will look in /etc/default/puppetserver instead)
```

### Settings don't take effect after applying

Restart the services:

```bash
sudo systemctl restart puppetserver
sudo systemctl restart puppetdb
```

### OVTune guesses the wrong role

Use `--role`:

```bash
./ovtune --suggest --role ca
```

### Heap too large, server OOMs

Reduce `-Xmx` and restart. OVTune's suggestions are conservative but your workload may vary.

---

## How OVTune Works

```
┌─────────────────────────────────────────────────────────┐
│  1. Detect OS (RHEL/Debian)                             │
│  2. Detect hardware (CPU, RAM)                          │
│  3. Detect role (CA / all-in-one / DB-only)             │
│  4. Read current /etc/sysconfig/{puppetserver,puppetdb} │
│  5. Apply tuning rules based on role + hardware         │
│  6. Suggest or apply (your choice)                      │
└─────────────────────────────────────────────────────────┘
```

Tuning rules are based on:
- [VoxDocs Server Admin Guide](https://github.com/cvquesty/voxdocs/blob/main/server-admin/README.md)
- OpenVox Server 8.x defaults
- Common Java tuning practices
- Real-world experience from openvox.example.com

---

## Development

### Running Tests

```bash
python3 -m pytest tests/
```

### Contributing

Pull requests welcome! Please:

1. Follow conventional commits (`feat:`, `fix:`, `docs:`, etc.)
2. Test on at least one RHEL and one Debian-family OS
3. Update documentation for any new options
4. Keep the friendly tone — no corporate-speak

---

## License

Apache 2.0 — same as OpenVox itself. Use it, modify it, share it.

---

## Credits

- Inspired by the OpenVox project's community spirit
- Tuning guidance from [VoxDocs](https://github.com/cvquesty/voxdocs)
- Java tuning rules from years of running Puppet at scale
- Built with ❤️ for the ops folks who just want their catalogs to compile faster

---

*Made with OpenVox. Tuned with OVTune. Deployed with confidence.*
