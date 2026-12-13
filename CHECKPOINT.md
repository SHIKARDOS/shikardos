# GitHub profile checkpoint — 2026-12-13

- Profile baseline: `3b76616da4ce885d50ee56d56ef5b189f7e92854`. Updated English and Russian README files together: they link to the corresponding user manuals and no longer advertise the radio and TV bundles.
- Replaced the ecosystem map in both README files. WebP SHA-256: `3d13f00bda45735a4c64d254c6a23b26c3e6126863cff68611a787ee8bef923c`.
- Audio README change: [`88c5200e1e89c3b846e03bf23bb0e7c57ef36815`](https://github.com/SHIKARDOS/shikardos-audio/commit/88c5200e1e89c3b846e03bf23bb0e7c57ef36815). Current app description documents personal stream URLs and playlists; historical releases and APKs are unchanged.
- Astra Max reviewed the catalogue dependency and historical APK references. Local Chromium rendering: profile RU and EN and Audio README at 390 and 1440 px; six successful renders, no horizontal overflow in the test fixture, no missing local images or links to the retired playlist repository. All three new manual destinations returned HTTP 200. This was not physical-device testing.
- This documentation change does not change the published APK or deploy the website. Catalogue repository removal is a separate GitHub action.
- Follow-up: verified the live profile after removing the Radio & TV pin and correcting the Audio repository card description. The remaining historical catalogue reference in the Audio README was removed at [`722252f5037c1d706cf20c3f613b3b3b61b8f6d4`](https://github.com/SHIKARDOS/shikardos-audio/commit/722252f5037c1d706cf20c3f613b3b3b61b8f6d4). This does not delete the playlist repository itself.
