# VST3 Builds

Prebuilt Release VST3 binaries for the plugins in [Earthquake Machines](https://github.com/eqmachine)'s
JUCE workspace. Each `<Plugin>.vst3` here is a full VST3 module bundle (Windows x86_64) — install by
copying the whole folder to `C:\Program Files\Common Files\VST3` (requires admin).

This repo exists purely as a binary backup/install point. Source code for each plugin lives in its own
repo; **this repo is not where you make changes** — rebuild from source and re-copy the bundle here to
update.

## Plugins and their source commit

| Plugin | Source repo | Built from commit | Build date |
|---|---|---|---|
| AuraHelix | [eqmachine/AuraHelix](https://github.com/eqmachine/AuraHelix) | `cc34b05` | 2026-11-29 |
| FFTDistortion | [eqmachine/FFTDistortion](https://github.com/eqmachine/FFTDistortion) | `a233b45` | 2026-12-23 |
| FallingSky | [eqmachine/FallingSky](https://github.com/eqmachine/FallingSky) | `c47c416` | 2026-08-25 |
| Xenportal | [eqmachine/Xenportal](https://github.com/eqmachine/Xenportal) | `a477323` | 2026-11-21 |
| EarthquakeDevice | [eqmachine/EarthquakeDevice](https://github.com/eqmachine/EarthquakeDevice) | `e9649ea` | 2026-08-13 |
| Zone | [eqmachine/Zone](https://github.com/eqmachine/Zone) | `ba28bf8` | 2026-08-14 |
| Facies | [eqmachine/Facies](https://github.com/eqmachine/Facies) | `041ceb3` | 2026-11-29 |
| Straylight | [eqmachine/Straylight](https://github.com/eqmachine/Straylight) | `3ee5e3f` | 2026-11-26 |
| Vortex | [eqmachine/Vortex](https://github.com/eqmachine/Vortex) | `c3cae61` | 2026-12-23 |
| Halat | [eqmachine/Halat](https://github.com/eqmachine/Halat) | `5badd9d` | 2026-11-28 |
| Monolith | [eqmachine/Monolith](https://github.com/eqmachine/Monolith) | `98b7cef` | 2026-11-26 |
| AmpWall | [eqmachine/AmpWall](https://github.com/eqmachine/AmpWall) | `78278e1` | 2026-11-28 |
| Bandolier | [eqmachine/Bandolier](https://github.com/eqmachine/Bandolier) | `064eac0` | 2026-12-08 |
| Obruk | [eqmachine/Obruk](https://github.com/eqmachine/Obruk) | `f1eb8c9` | 2026-12-24 |
| Rift | [eqmachine/Rift](https://github.com/eqmachine/Rift) | `0ac59ca` | 2026-12-24 |
| Unease | [eqmachine/Unease](https://github.com/eqmachine/Unease) | `5cdb4ab` | 2026-12-25 |

## Installing on a new machine

1. Copy the `.vst3` folder(s) you need from this repo into `C:\Program Files\Common Files\VST3`
   (admin required).
2. Rescan plugins in your DAW.

No JUCE, Visual Studio, or build step needed for this — that's only required if you want to modify a
plugin's DSP/UI, in which case go to that plugin's own source repo.

## Updating a binary here

After changing a plugin and rebuilding (see the source repo's own build instructions):

```bash
rm -rf "<Plugin>.vst3"
cp -r "<SourceRepo>/Builds/VisualStudio2026/x64/Release/VST3/<Plugin>.vst3" .
git add "<Plugin>.vst3"
git commit -m "Update <Plugin>.vst3 (source commit <hash>)"
git push
```

Update this README's commit-hash table in the same commit so the binary and the source state it was
built from stay traceable.
