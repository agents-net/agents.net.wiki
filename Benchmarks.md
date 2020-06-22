This page should be updated with each release. This benchmark was made with 2020.6.0.
# Minimal overhead
This benchmark shows the minimal overhead needed to delegate the work to background threads.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.900 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=3.1.101
  [Host]     : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT
  DefaultJob : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT


```
|       Method |       Mean |    Error |    StdDev |     Median | Ratio | RatioSD |
|------------- |-----------:|---------:|----------:|-----------:|------:|--------:|
| SingleThread |   785.1 μs | 34.57 μs | 101.92 μs |   743.4 μs |  1.00 |    0.00 |
|   ThreadPool | 1,472.8 μs | 25.06 μs |  23.44 μs | 1,479.1 μs |  1.59 |    0.08 |
|      TaskRun | 1,607.2 μs | 27.10 μs |  27.83 μs | 1,600.9 μs |  1.74 |    0.11 |
# Sequential overhead
This compares sequential execution - which is the worst case scenario for the framework - of simple single thread execution with the agent framework. Duration -1 means using `Thread.SpinWait(15)` and 1 means using `Thread.Sleep(1)`.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.900 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=3.1.101
  [Host]     : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT
  DefaultJob : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT


```
|                       Method | Duration |           Mean |        Error |       StdDev | Ratio | RatioSD |
|----------------------------- |--------- |---------------:|-------------:|-------------:|------:|--------:|
|                 **SingleThread** |       **-1** |       **706.2 μs** |     **10.31 μs** |      **9.64 μs** |  **1.00** |    **0.00** |
|               AgentFramework |       -1 |     2,236.4 μs |     23.61 μs |     22.08 μs |  3.17 |    0.06 |
| AgentFrameworkReusingMessage |       -1 |     1,906.6 μs |     11.67 μs |     10.35 μs |  2.70 |    0.04 |
|                              |          |                |              |              |       |         |
|                 **SingleThread** |        **1** | **1,825,698.5 μs** | **32,689.28 μs** | **30,577.57 μs** |  **1.00** |    **0.00** |
|               AgentFramework |        1 | 1,888,478.0 μs | 37,445.75 μs | 36,776.74 μs |  1.04 |    0.03 |
| AgentFrameworkReusingMessage |        1 | 1,892,421.5 μs | 32,538.45 μs | 30,436.49 μs |  1.04 |    0.03 |
# Logging overhead
This benchmark shows the sequential overhead when logging is enabled. To make it fair the comparison also logs each cycle in the single thread case. Duration -1 means using `Thread.SpinWait(15)` and 1 means using `Thread.Sleep(1)`.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.900 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=3.1.101
  [Host]     : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT
  DefaultJob : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT


```
|         Method | Duration |        Mean |     Error |    StdDev | Ratio | RatioSD |
|--------------- |--------- |------------:|----------:|----------:|------:|--------:|
|   **SingleThread** |       **-1** |    **13.46 ms** |  **0.947 ms** |  **2.777 ms** |  **1.00** |    **0.00** |
| AgentFramework |       -1 |    29.47 ms |  1.716 ms |  5.006 ms |  2.31 |    0.78 |
|                |          |             |           |           |       |         |
|   **SingleThread** |        **1** | **1,896.96 ms** | **26.087 ms** | **24.401 ms** |  **1.00** |    **0.00** |
| AgentFramework |        1 | 2,004.29 ms | 38.689 ms | 36.190 ms |  1.06 |    0.02 |
# Parallel execution
This benchmark executes 2000 workloads parallel. It compares the agent framework with `Parallel.ForEach` - which should be the gold standard - and sequential execution.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.900 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=3.1.101
  [Host]     : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT
  DefaultJob : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT


```
|         Method | Duration |        Mean |     Error |    StdDev | Ratio | RatioSD |
|--------------- |--------- |------------:|----------:|----------:|------:|--------:|
|   **SingleThread** |       **-1** |    **13.46 ms** |  **0.947 ms** |  **2.777 ms** |  **1.00** |    **0.00** |
| AgentFramework |       -1 |    29.47 ms |  1.716 ms |  5.006 ms |  2.31 |    0.78 |
|                |          |             |           |           |       |         |
|   **SingleThread** |        **1** | **1,896.96 ms** | **26.087 ms** | **24.401 ms** |  **1.00** |    **0.00** |
| AgentFramework |        1 | 2,004.29 ms | 38.689 ms | 36.190 ms |  1.06 |    0.02 |
# File Manipulation
This is more of a real life scenario. 2000 files are scanned from which 400 files are manipulated. Again the agent framework is compared to `Parallel.ForEach` and sequential execution and a combination of the agent framework with `Parallel.ForEach`.
``` ini

BenchmarkDotNet=v0.12.1, OS=Windows 10.0.18363.900 (1909/November2018Update/19H2)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=3.1.101
  [Host]     : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT
  DefaultJob : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT


```
|                        Method |     Mean |   Error |  StdDev | Ratio | RatioSD |
|------------------------------ |---------:|--------:|--------:|------:|--------:|
|                  SingleThread | 333.9 ms | 6.47 ms | 5.73 ms |  1.00 |    0.00 |
|               ParallelForEach | 106.5 ms | 2.67 ms | 7.78 ms |  0.30 |    0.02 |
|                AgentFramework | 134.1 ms | 2.90 ms | 8.37 ms |  0.41 |    0.03 |
| AgentFrameworkParallelForEach | 106.8 ms | 2.98 ms | 8.59 ms |  0.34 |    0.03 |
