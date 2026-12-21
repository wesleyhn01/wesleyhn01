# Wesley

Software engineer working in C++, Java and embedded C.

📫 contact@wesleyhnguyen.com

## In progress

**Handheld Multi-Sensor People Detector** (C, C++, FreeRTOS, Embedded Linux)

A handheld device that finds moving and stationary people by fusing two 60 GHz radars, a thermal camera and an IMU, with a real-time C++ Kalman tracker that detects stationary people by their breathing. Currently at 96% detection across 40 trials out to 5 m, with under 150 ms latency.

*Public repo and technical write-up in progress.*

## Open source contributions

**Merged**

- [nlohmann/json #6252](https://github.com/nlohmann/json/pull/6252): close a test's file stream before deletion so the C++ test passes on Windows
- [nlohmann/json #6253](https://github.com/nlohmann/json/pull/6253): make the docs structure checker work on Windows (UTF-8 reads, path separators)
- [nlohmann/json #6259](https://github.com/nlohmann/json/pull/6259): normalize include paths so amalgamation stops including json.hpp twice on Windows
- [nanopb #1258](https://github.com/nanopb/nanopb/pull/1258): CI regression test for the API updater (GitHub Actions, Makefile, C)

**In review**

- [aws/s2n-tls #6261](https://github.com/aws/s2n-tls/pull/6261): map protocol errors to RFC-required TLS alerts (C)
- [nasa/fprime #6668](https://github.com/nasa/fprime/pull/6668): make CI config profiles reach the compiler
