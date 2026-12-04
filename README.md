# Mariachi Rumble — releases

Quest builds of **Mariachi Rumble**, a free Día de Muertos rhythm brawler by [Round Tower](https://round-tower.ie):
skeleton mariachis, instruments as weapons, and a hit on the beat hits harder. Play the whole town
before sunrise.

**Get it on SideQuest:** https://sidequestvr.com/app/62612/mariachi-rumble

**Also on phones and tablets:** [iPhone and iPad on the App Store](https://apps.apple.com/app/id6828958041)
and [Android on Google Play](https://play.google.com/store/apps/details?id=ie.roundtower.mariachirumble.phone).
The game's page is https://round-tower.ie/mariachi-rumble/.

This repository holds release builds only. SideQuest downloads new versions from here. The game's
source code is not public.

## Which headsets

Meta Quest 2, Quest 3, Quest 3S and Quest Pro. **Not the original Quest 1:** its system software
won't start an app that lists the newer headsets.

## Checking a download is really ours

Every APK here is signed with the same release key. Its certificate's SHA-256 fingerprint is:

```
93:3D:A6:95:EA:90:EB:9C:F9:48:10:E3:67:7C:28:B6:BD:D9:B6:DE:B7:F9:DE:D3:FA:CC:57:F3:DD:B4:38:43
```

With the Android SDK installed: `apksigner verify --print-certs mariachi-rumble-<version>.apk`.
Each release's notes also list the SHA-256 of the APK file itself.

## Licence

© Round Tower. All rights reserved. You're welcome to install and play these builds. Please don't
redistribute or modify them.
