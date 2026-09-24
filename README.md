# Nurhat Duman — kişisel site

Modern, PWA destekli tanıtım / portfolyo sayfası.

**Canlı (GitHub Pages kurulunca):** `https://nrhtdmn.github.io/nurhatduman/`

## Özellikler

- Marka odaklı hero + topoğrafik atmosfer
- GitHub ve yerel projelerden seçili işler (filtreli)
- Service Worker ile çevrimdışı önbellek
- Ana ekrana eklenebilir PWA (`manifest` + ikonlar)

## Yerel önizleme

Statik sunucu gerekir (service worker için):

```bash
npx --yes serve .
```

veya

```bash
python -m http.server 5173
```

Tarayıcıda `http://localhost:5173` açın.

## GitHub Pages

1. Bu klasörü `nrhtdmn/nurhatduman` reposuna push edin.
2. Settings → Pages → Source: `main` / root (veya `docs`).
3. Birkaç dakika sonra site yayında olur.
