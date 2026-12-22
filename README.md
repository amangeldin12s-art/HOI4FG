# HOI4FG

Frame generation layer for **Hearts of Iron IV** running through **DXVK** (DirectX 11 to Vulkan).
It is built from [ghostframe](https://github.com/Lyamon4/ghostframe) (MIT, by Lyamon4) plus the small patches in
`patches/`, and is used by the Steam Workshop mod **HoI4 DXVK Installer** (it ships `ghostframe_layer.dll` and
switches it on for `hoi4.exe`).

Слой генерации кадров для **Hearts of Iron IV** через **DXVK**. Собирается из
[ghostframe](https://github.com/Lyamon4/ghostframe) (MIT, автор Lyamon4) плюс небольшие патчи из `patches/`,
используется Workshop-модом **HoI4 DXVK Installer**.

## How it is built / Как собирается

`.github/workflows/ci.yml` on every push to `main` (or manually: Actions -> build -> Run workflow):

1. clones upstream ghostframe at the pinned commit and applies `patches/*.patch`;
2. builds `ghostframe_layer.dll` on a GitHub Windows runner;
3. publishes it as the artifact `hoi4fg-layer-windows-x64` and as a pre-release `build-N` with
   `ghostframe_layer.sha256` (downloadable without logging in);
4. on Linux runs the engine tests and a Vulkan test game through the layer on a software GPU, and checks that the
   default log file is written.

## Patches / Патчи

- `0001-persistent-log.patch`: a log file without environment variables. For programs that have an entry in
  `games.cfg` (`hoi4.exe=on`) the layer writes `%LOCALAPPDATA%\ghostframe\ghostframe.log`: the requested swapchain
  (format, size, present mode, image count, usage), the `pNext` chain of the first present, the real reason for
  passing frames through untouched, and every five seconds "real fps -> presented fps".
  Upstream writes a log only if `GHOSTFRAME_LOG` is set, which is hard to do for a game started by Steam.

## Notes

- Interpolation adds about one real frame of latency and needs a decent base frame rate (30-60 FPS looks best).
  At 20 FPS expect artifacts. It makes motion smoother; it does not make the game simulation faster.
- License: MIT. The upstream copyright notice is preserved (`LICENSE`, and `LICENSE-upstream.txt` next to the DLL).
