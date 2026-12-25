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

## Quality and hardware reports

Choose **Auto**, **Low**, **Medium**, **High**, **Very High** or **High + RT**. A click on a comparison row also selects the preset.

- Auto favors the highest distinct non-RT tier projected to reach your target. When necessary it falls back to Low.
- Low and Medium use median ratios across other games on the same GPU if a tier lacks native measurements. Very High maps to the highest non-RT preset in the dataset. Mafia and F1 23 cap this tier at High and display that limitation.
- High + RT is available on the listed RTX GPUs for Cyberpunk 2077, Forza Horizon 5, F1 23 and Returnal. F1 23 uses a separate regression trained on four Ultra High results with RT. The other three games use a what-if slider. The initial 35% loss is an adjustable example, not a measured penalty. Some games have different names for their RT settings.
- **Target fit** keeps your GPU if possible. Otherwise it selects the closest estimate that reaches the goal. **Fastest** maximizes the predicted average among eligible GPUs before CPU limits. Neither column models price or availability.
- On startup, Framewise checks the WebGL renderer and estimated screen dimensions. Only recognized laptop GPUs and matching resolutions are selected. A 3050 needs a clear VRAM variant. Integrated graphics, browser privacy settings and zoom may limit results. Logical processor counts and approximate memory are hints only. Fields marked Example are defaults. Override any value manually or use Detect system again to retry. On Windows, run dxdiag, choose Save All Information and import the English text report locally to match supported CPU, RAM and laptop GPU entries. The report is not uploaded. Applying matches resets calibration. CPU specifications describe the selected processor. A measured CPU time in milliseconds sets an approximate cap of 1000 divided by the time. GPU time helps compare the two stages on the tested preset. Times within 10% of the slower stage are reported as close. These are diagnostic hints, not a trace of your system.
- Uncapped FPS calibration adjusts the selected GPU within the same rendering mode only. Changing hardware, resolution, game or tested preset clears readings. The exported text file includes the hardware report and GPU picks.
- On the hosted dashboard, changing games starts a muted YouTube trailer. Use the video controls, stop the trailer or open the publisher’s video directly. Reduced motion disables initial autoplay and animated transitions. Videos are illustrative and do not show the measured device. The embedded player connects to YouTube. Hardware readings remain in your browser.

### Ray tracing references

[F1 23 benchmark method](https://www.notebookcheck.net/F1-23-technical-review-Laptop-and-desktop-benchmarks.728450.0.html) · [Cyberpunk 2077](https://www.nvidia.com/en-us/geforce/news/cyberpunk-2077-rtx-dlss-out-now/) · [Forza Horizon 5](https://www.nvidia.com/en-us/geforce/news/gfecnt/202211/more-november-2022-rtx-dlss-game-updates/) · [Returnal](https://www.nvidia.com/en-us/geforce/news/returnal-dlss-3-upgrade-available-now/)

### CPU specifications

- [AMD Ryzen 7 7445HS](https://www.amd.com/en/products/processors/laptop/ryzen/7000-series/amd-ryzen-7-7445hs.html)
- [AMD Ryzen 5 5600H](https://www.amd.com/en/support/downloads/drivers.html/processors/ryzen/ryzen-5000-series/amd-ryzen-5-5600h.html)
- [AMD Ryzen 7 7735HS](https://www.amd.com/en/products/processors/laptop/ryzen/7000-series/amd-ryzen-7-7735hs.html)
- [AMD Ryzen 7 7840HS](https://www.amd.com/en/products/processors/laptop/ryzen/7000-series/amd-ryzen-7-7840hs.html)
- [Intel Core i5-11400H](https://www.intel.com/content/www/us/en/products/sku/213805/intel-core-i511400h-processor-12m-cache-up-to-4-50-ghz/specifications.html)
- [Intel Core i5-12450H](https://www.intel.com/content/www/us/en/products/sku/132222/intel-core-i512450h-processor-12m-cache-up-to-4-40-ghz/specifications.html)
- [Intel Core i5-13420H](https://www.intel.com/content/www/us/en/products/sku/232173/intel-core-i513420h-processor-12m-cache-up-to-4-60-ghz/specifications.html)
- [Intel Core i7-12700H](https://www.intel.com/content/www/us/en/products/sku/132228/intel-core-i712700h-processor-24m-cache-up-to-4-70-ghz/specifications.html)
- [Intel Core i7-13620H](https://www.intel.com/content/www/us/en/products/sku/232130/intel-core-i713620h-processor-24m-cache-up-to-4-90-ghz/specifications.html)
- [Intel Core 5 205H](https://www.intel.com/content/www/us/en/products/sku/246026/intel-core-5-processor-205h-12m-cache-up-to-4-80-ghz/specifications.html)

### Official videos

- [Red Dead Redemption 2](https://www.youtube.com/watch?v=SXvQ1nK4oxk)
- [Cyberpunk 2077](https://www.youtube.com/watch?v=BO8lX3hDU30)
- [Mafia: Definitive Edition](https://www.youtube.com/watch?v=6BEl4x0xIJk)
- [The Witcher 3](https://www.youtube.com/watch?v=nYwe_WHARdc)
- [Forza Horizon 5](https://www.youtube.com/watch?v=FYH9n37B7Yw)
- [Baldur’s Gate 3](https://www.youtube.com/watch?v=XuCfkgaaa08)
- [Grand Theft Auto V](https://www.youtube.com/watch?v=QkkoHAzjnUs)
- [Far Cry 5](https://www.youtube.com/watch?v=7KRnOXQswrk)
- [F1 23](https://www.youtube.com/watch?v=wHNgoRCWqTg)
- [Returnal](https://www.youtube.com/watch?v=OKZV00Esu54)
