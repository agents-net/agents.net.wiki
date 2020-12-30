This page should be updated with each release. This benchmark was made with 2021.0.0.

# Minimal overhead
This benchmark shows the minimal overhead needed to delegate the work to background threads.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.1256 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=5.0.101
  [Host]     : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT
  DefaultJob : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT


```
|       Method |       Mean |    Error |   StdDev | Ratio | RatioSD |
|------------- |-----------:|---------:|---------:|------:|--------:|
| SingleThread |   657.7 μs | 13.08 μs | 26.43 μs |  1.00 |    0.00 |
|   ThreadPool | 1,463.3 μs | 29.11 μs | 36.81 μs |  2.22 |    0.09 |
|      TaskRun | 1,603.9 μs | 31.82 μs | 46.64 μs |  2.43 |    0.10 |

# Sequential overhead
This compares sequential execution - which is the worst case scenario for the framework - of simple single thread execution with the agent framework. Duration -1 means using `Thread.SpinWait(15)` and 1 means using `Thread.Sleep(1)`.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.1256 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=5.0.101
  [Host]     : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT
  DefaultJob : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT


```
|                       Method | Duration |            Mean |         Error |        StdDev | Ratio | RatioSD |
|----------------------------- |--------- |----------------:|--------------:|--------------:|------:|--------:|
|                 **SingleThread** |       **-1** |        **645.3 μs** |      **12.71 μs** |      **11.89 μs** |  **1.00** |    **0.00** |
|               AgentFramework |       -1 |      2,145.9 μs |      41.63 μs |      46.27 μs |  3.32 |    0.09 |
| AgentFrameworkReusingMessage |       -1 |      1,761.5 μs |      21.50 μs |      19.06 μs |  2.73 |    0.05 |
|                              |          |                 |               |               |       |         |
|                 **SingleThread** |        **1** | **16,842,688.1 μs** | **203,896.57 μs** | **180,749.00 μs** |  **1.00** |    **0.00** |
|               AgentFramework |        1 | 16,901,956.1 μs | 179,898.70 μs | 168,277.36 μs |  1.00 |    0.02 |
| AgentFrameworkReusingMessage |        1 | 16,854,929.9 μs | 153,595.07 μs | 143,672.92 μs |  1.00 |    0.02 |

# Logging overhead
This benchmark shows the sequential overhead when logging is enabled. To make it fair the comparison also logs each cycle in the single thread case. Duration -1 means using `Thread.SpinWait(15)` and 1 means using `Thread.Sleep(1)`.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.1256 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=5.0.101
  [Host]     : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT
  DefaultJob : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT


```
|         Method | Duration |          Mean |       Error |     StdDev | Ratio | RatioSD |
|--------------- |--------- |--------------:|------------:|-----------:|------:|--------:|
|   **SingleThread** |       **-1** |      **2.015 ms** |   **0.0395 ms** |  **0.0527 ms** |  **1.00** |    **0.00** |
| AgentFramework |       -1 |     30.057 ms |   0.5983 ms |  1.4102 ms | 14.83 |    0.78 |
|                |          |               |             |            |       |         |
|   **SingleThread** |        **1** | **16,889.451 ms** |  **96.3038 ms** | **80.4181 ms** |  **1.00** |    **0.00** |
| AgentFramework |        1 | 16,902.116 ms | 106.0149 ms | 99.1664 ms |  1.00 |    0.01 |

# Parallel execution
This benchmark executes 2000 workloads parallel. It compares the agent framework with `Parallel.ForEach` - which should be the gold standard - and sequential execution.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.1256 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=5.0.101
  [Host]     : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT
  DefaultJob : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT


```
|          Method |     Mean |    Error |   StdDev | Ratio |
|---------------- |---------:|---------:|---------:|------:|
|    SingleThread | 32.131 s | 0.1227 s | 0.1025 s |  1.00 |
| ParallelForEach |  1.046 s | 0.1482 s | 0.4205 s |  0.05 |
|  AgentFramework |  1.144 s | 0.0587 s | 0.1711 s |  0.04 |

# File Manipulation
This is more of a real life scenario. 2000 files are scanned from which 400 files are manipulated. Again the agent framework is compared to `Parallel.ForEach` and sequential execution and a combination of the agent framework with `Parallel.ForEach`.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.1256 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=5.0.101
  [Host]     : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT
  DefaultJob : .NET Core 3.1.7 (CoreCLR 4.700.20.36602, CoreFX 4.700.20.37001), X64 RyuJIT


```
|                        Method |      Mean |    Error |   StdDev |    Median | Ratio | RatioSD |
|------------------------------ |----------:|---------:|---------:|----------:|------:|--------:|
|                  SingleThread | 235.25 ms | 4.671 ms | 9.953 ms | 234.34 ms |  1.00 |    0.00 |
|               ParallelForEach |  76.73 ms | 2.048 ms | 6.005 ms |  76.91 ms |  0.32 |    0.03 |
|                AgentFramework |  81.01 ms | 1.593 ms | 3.464 ms |  79.78 ms |  0.35 |    0.02 |
| AgentFrameworkParallelForEach |  75.68 ms | 1.494 ms | 3.609 ms |  75.21 ms |  0.32 |    0.02 |
