# OpenJDK with Shenandoah GC mobile port

![Java](https://img.shields.io/badge/Java-OpenJDK-ED8B00?logo=openjdk&logoColor=white)
![GC](https://img.shields.io/badge/GC-Shenandoah-EE0000?logo=redhat&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Platform](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=ios&logoColor=white)

This guide explains how **Shenandoah GC** works in OpenJDK and why **NUMA (Non-Uniform Memory Access)** must be disabled when running it on Android environments (such as PojavLauncher or embedded Android systems).

---

## 📌 Overview: What is Shenandoah GC?

**Shenandoah GC** is a low-latency, concurrent garbage collector for the Java Virtual Machine (JVM) developed by Red Hat. Introduced as an experimental feature in Java 12 and made production-ready in Java 15, its primary goal is to keep GC pause times short and predictable (**typically under 10 ms**), regardless of heap size.

### Key Mechanisms
Unlike traditional collectors that rely on long **Stop-The-World (STW)** pauses to move objects, Shenandoah performs most of its work concurrently while your application threads keep running:
* **Region-Based Heap:** Divides the heap into small, equal-sized regions to prioritize cleaning regions with the most garbage.
* **Load-Reference Barriers (LRBs):** Intercepts object reference reads during compaction to ensure the application always accesses the up-to-date copy of an object.
* **Concurrent Evacuation:** Copies live objects from fragmented regions to free regions in the background.

### The GC Cycle
1. **Init Mark (STW):** Brief pause to prepare the heap and scan GC roots.
2. **Concurrent Marking:** Traces live objects while the application runs.
3. **Final Mark (STW):** Brief pause to finish marking objects modified during the previous phase.
4. **Concurrent Evacuation:** Moves live objects to free regions concurrently.
5. **Init / Concurrent Update Refs:** Updates references to point to the newly moved objects.
6. **Final Update Refs (STW):** Quick final pause to update remaining GC roots and reclaim empty regions.

---

## ⚠️ Important: Why NUMA is Disabled on mobile

When running OpenJDK with Shenandoah GC on Android, **NUMA (`Non-Uniform Memory Access`) is disabled** for the following reasons:

1. **Android Uses UMA Hardware:** Mobile devices rely on a **System-on-Chip (SoC)** architecture with **Uniform Memory Access (UMA)**. All CPU cores share a single, unified pool of RAM with equal access latency—there are no separate memory nodes like on multi-socket servers.
2. **Lack of Kernel & Bionic Support:** The mobile kernel do not include NUMA libraries (such as `libnuma`) or enable NUMA system calls (`mbind`, `set_mempolicy`, etc.).
3. **Prevents Startup Warnings & Overhead:** Explicitly disabling NUMA avoids failed memory-node queries, unnecessary initialization overhead, and warning logs during JVM startup.

---

## 🚀 Usage

To enable Shenandoah GC and explicitly disable NUMA on Android, pass the following JVM flags:

```bash
-XX:+UnlockExperimentalVMOptions -XX:+UseShenandoahGC -XX:-UseNUMA -Xlog:gc     
```
---

## 💡 When to Use Shenandoah GC

| ✅ Recommended | ❌ Not Recommended |
| :--- | :--- |
| Latency-sensitive apps (APIs, real-time processing, game servers) | Workloads where maximum raw CPU throughput is the top priority |
| Applications with large heaps where sudden pauses hurt UX | Tightly CPU-constrained environments sensitive to barrier overhead |

## Building 

### Setup
#### Android
- Download Android NDK r10e from https://developer.android.com/ndk/downloads/older_releases.html and place it in this directory (Can't automatically download because of EULA)
- **Warning**: Do not attempt to build use newer or older NDK, it will lead to compilation errors.

#### iOS
- You should get latest Xcode (tested with Xcode 12).

### Platform and architecture specific environment variables
<table>
      <thead>
        <tr>
          <th></th>
          <th align="center" colspan="7">Environment variables</th>
        </tr>
        <tr>
          <th>Platform - Architecture</th>
          <th align="center">TARGET</th>
          <th align="center">TARGET_JDK</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Android - armv8/aarch64</td>
          <td align="center">aarch64-linux-android</td>
          <td align="center">aarch64</td>
        </tr>
        <tr>
          <td>Android - armv7/aarch32</td>
          <td align="center">arm-linux-androideabi</td>
          <td align="center">arm</td>
        </tr>
        <tr>
          <td>Android - x86/i686</td>
          <td align="center">i686-linux-android</td>
          <td align="center">x86</td>
        </tr>
        <tr>
          <td>Android - x86_64/amd64</td>
          <td align="center">x86_64-linux-android</td>
          <td align="center">x86_64</td>
        </tr>
        <tr>
          <td>iOS/iPadOS - armv8/aarch64</td>
          <td align="center">aarch64-macos-ios</td>
          <td align="center">aarch64</td>
        </tr>
      </tbody>
	</table>

### Run in this directory:
```
export BUILD_IOS=1 # only when targeting iOS, default is 0 (target Android)

export BUILD_FREETYPE_VERSION=[2.6.2/.../2.10.4] # default: 2.10.4
export JDK_DEBUG_LEVEL=[release/fastdebug/debug] # default: release
export JVM_VARIANTS=[client/server] # default: client (aarch32), server (other architectures)

# Setup NDK, run once (Android only)
./extractndk.sh
./maketoolchain.sh 

# Get CUPS, Freetype and build Freetype
./getlibs.sh
./buildlibs.sh

# Clone JDK, run once
./clonejdk.sh

# Configure JDK and build, if no configuration is changed, run makejdkwithoutconfigure.sh instead
./buildjdk.sh

# Pack the built JDK
./removejdkdebuginfo.sh
./tarjdk.sh
```
