# Framewise · AI Gaming Performance Advisor

[Open the dashboard](https://kaizenn097.github.io/framewise/)

Choose a game, laptop GPU, resolution and FPS target to compare graphics presets. Enter a measured average to calibrate the estimates for your own laptop. Your readings stay in your browser.

This repository contains the self-contained web dashboard. Python precomputed the estimates for 10 games and 8 laptop GPUs. Matching 1080p estimates blend the published average with a regression model. Other resolutions use approximate scaling. Real performance varies with game version, CPU, memory, power and cooling.

## Benchmark references

The model uses selected 1080p averages from these Notebookcheck laptop benchmark pages.

- [GTX 1650](https://www.notebookcheck.net/NVIDIA-GeForce-GTX-1650-Laptop-GPU.416044.0.html)
- [RTX 2060](https://www.notebookcheck.net/NVIDIA-GeForce-RTX-2060-Laptop-Graphics-Card.384946.0.html)
- [RTX 2070](https://www.notebookcheck.net/NVIDIA-GeForce-RTX-2070-Laptop-Graphics-Card.384936.0.html)
- [RTX 3050 4 GB](https://www.notebookcheck.net/NVIDIA-GeForce-RTX-3050-Laptop-GPU-Benchmarks-and-Specs.513790.0.html)
- [RTX 3050 6 GB](https://www.notebookcheck.net/NVIDIA-GeForce-RTX-3050-6GB-Laptop-GPU-GPU-Benchmarks-and-Specs.692276.0.html)
- [RTX 3060](https://www.notebookcheck.net/NVIDIA-GeForce-RTX-3060-Mobile-GPU-Benchmarks-and-Specs.497453.0.html)
- [RTX 4050](https://www.notebookcheck.net/NVIDIA-GeForce-RTX-4050-Laptop-GPU-Benchmarks-and-Specs.675695.0.html)
- [RTX 4060](https://www.notebookcheck.net/NVIDIA-GeForce-RTX-4060-Laptop-GPU-Benchmarks-and-Specs.675692.0.html)

The Witcher 3 and GTA V refer to the classic editions. Cyberpunk 2077 uses the FSR-off entry. Forza Horizon 5 uses Extreme as its highest listed preset.
