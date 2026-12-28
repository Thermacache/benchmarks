# ThermaCache AI benchmarks

ThermaCache is a Layer-7 inference gateway for LLM serving that aims to keep KV-cache reuse high without letting GPUs run hot enough to slow down. This repository doesn't describe how it works internally.

## Results so far

* **December 2026, two rented data-centre GPUs:** ThermaCache matched SGLang's cache-aware router on response time and beat round-robin routing.
* **Not yet tested:** the GPUs in that test never got hot enough to slow down, so the benefit of steering work away from hot GPUs hasn't been measured. That is the next test.

Figures that earlier versions of this README showed came from prototype notebooks and scripted simulations, not from measurements, so they have been taken out.
