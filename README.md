# Legend 00-01 veri paketleri

Legend 00-01 mobil oyununun indirilebilir veri paketleri. Uygulama
`manifest.json` dosyasını okur, daha yeni bir paket varsa indirir ve
SHA-256 ile doğrular.

Paketler `celgun/retro-cm-0001` reposundaki `packages/engine/bin/build_pack.dart`
ve `bin/make_manifest.dart` ile üretilir. Yeni sürüm için paketi ve
manifest'i birlikte güncelleyin.
