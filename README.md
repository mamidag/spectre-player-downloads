# Spectre Player downloads

## Android

[Download signed Android release packages](https://github.com/mamidag/spectre-player-downloads/releases).

## Samsung Tizen and LG webOS

[Download and setup guide / TV indirme ve kurulum rehberi](https://panel.spectreplayers.com/tv/)

| Platform | Package | Installation |
| --- | --- | --- |
| Samsung Tizen 5.5+ | [Signed WGT 0.1.13](https://github.com/mamidag/spectre-player-downloads/releases/download/tizen-v0.1.13/SpectrePlayer-0.1.13.wgt) · [Panel WGT](https://panel.spectreplayers.com/tizen) | Enable Developer Mode and select the downloaded file in [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung#readme). |
| LG webOS 7.4+ | [Homebrew IPK 0.1.13](https://github.com/mamidag/spectre-player-downloads/releases/download/webos-v0.1.13/com.spectreplayers.tv_0.1.13_all.ipk) · [Panel IPK](https://panel.spectreplayers.com/webos) | Enable [Developer Mode](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app) and install the file with [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop). Renew the developer session before it expires. |

The [Apps2Samsung catalog](https://github.com/Apps2Samsung/tizen-community-packages#readme) tracks releases with the `tizen-v` tag prefix. The signed WGT above is available immediately. The catalog updates on its own schedule. The [Homebrew manifest](webos/webos.json) tracks the webOS community release. The panel may serve an earlier version.
For manual updates, install the new IPK over the existing community edition. [Check the Homebrew catalog submission](https://github.com/webosbrew/apps-repo/pull/404).
The webOS community edition uses `com.spectreplayers.tv` and installs separately from the LG store edition.
The player is free. Bring your own authorized TV service. The local demo uses sample clips.
The webOS package includes legacy files, but compatibility with webOS 5 and 6 has not been confirmed on a physical TV.

Oynatıcı ücretsizdir. Yayın hizmetinizi kendiniz sağlarsınız. Panelde daha eski bir sürüm bulunabilir. Elle güncellemek için yukarıdaki Homebrew IPK dosyasını mevcut topluluk sürümünün üzerine kurun.
LG topluluk sürümü ayrı kurulur. Geliştirici oturumunu süresi dolmadan uzatın.

## VIDAA

Open [Spectre Player](https://panel.spectreplayers.com/vidaa/) in the TV browser. The same link works across releases.
If the browser offers **Add to Home**, select it to save a shortcut.
You can try the built-in demo without signing in. For personal playback, use only playlists you have permission to watch.

TV tarayıcısında [Spectre Player’ı açın](https://panel.spectreplayers.com/vidaa/). Yeni sürümlerde aynı adresi kullanabilirsiniz.
Tarayıcıda **Ana Sayfaya Ekle** seçeneği varsa kısayol oluşturabilirsiniz.
Oturum açmadan Demo Paket’i deneyebilirsiniz. Yalnızca izleme hakkına sahip olduğunuz içerikleri kullanın.

[VIDAA catalog (JSON)](vidaa/repo.json) · [Privacy](https://panel.spectreplayers.com/privacy?lang=en) · [Support](https://panel.spectreplayers.com/support?lang=en)
