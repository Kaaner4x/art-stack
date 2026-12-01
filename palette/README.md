# Renk Paletleri (Color Palettes)

Bu klasör, iki farklı gradyan koleksiyonuna ait toplam **18 adet** renk paleti referans görselini içerir:

- **Gradient Index · Celestial** (10 palet — `OKLCH`, 6 durak)
- **GR8R Studio · Color Lab** (8 palet — `OKLAB`, 3–4 durak)

---

## Gradient Index · Celestial

Tüm paletler `180°` doğrusal (linear) gradyan, `OKLCH` renk uzayı ve `%0 / %20 / %40 / %60 / %80 / %100` konumlarında 6 renk durağı kullanır.

| # | Palet | Dosya | Açıklama | Renk Kodları (0% → 100%) |
| :-: | :--- | :--- | :--- | :--- |
| 01 | **Comet** | [comet.jpeg](./comet.jpeg) | *A frozen traveller with a tail of light.* | `#E8F7FF` `#2E8BFF` `#2A2E9A` `#0E1240` `#3A3AB0` `#0050C8` |
| 02 | **Orbit** | [orbit.jpeg](./orbit.jpeg) | *Everything falling, and never quite landing.* | `#0B1A5A` `#2A4BFF` `#8FB8FF` `#E9E4FF` `#9A7BFF` `#3A1C8C` |
| 03 | **Andromeda** | [andromeda.jpeg](./andromeda.jpeg) | *Our nearest galaxy, on its way to meet us.* | `#7A1FFF` `#F05AC8` `#4A0A6A` `#140A24` `#6E1FD6` `#E2A6FF` |
| 04 | **Parallax** | [parallax.jpeg](./parallax.jpeg) | *How far a star is, measured by moving.* | `#1B0B3A` `#5B2BD6` `#B79CFF` `#FFE3F5` `#FF7AC8` `#6A1A7A` |
| 05 | **Redshift** | [redshift.jpeg](./redshift.jpeg) | *Light stretching as the universe pulls away.* | `#6A5A7A` `#F4F2F8` `#B8B0C8` `#FF6A8A` `#FF1A7A` `#6A3A9A` |
| 06 | **Pulsar** | [pulsar.jpeg](./pulsar.jpeg) | *A dead star spinning, flashing like a lighthouse.* | `#1A0030` `#FF2E88` `#FFB3D9` `#FFFFFF` `#6AE0FF` `#0040FF` |
| 07 | **Stardust** | [stardust.jpeg](./stardust.jpeg) | *What everything, including us, is made of.* | `#FFD6F0` `#C084FC` `#3B82F6` `#FDE68A` `#FB7185` `#4C1D95` |
| 08 | **Supernova** | [supernova.jpeg](./supernova.jpeg) | *A star burning through everything it has, all at once.* | `#FFEDE0` `#FF5A1F` `#E8001C` `#5A0820` `#C8102E` `#FF8A00` |
| 09 | **Flare** | [flare.jpeg](./flare.jpeg) | *A burst off the sun's surface, gone in minutes.* | `#FF3D2E` `#FF8A1F` `#FFD24A` `#FFF7E0` `#FF9AC8` `#B8146A` |
| 10 | **Quasar** | [quasar.jpeg](./quasar.jpeg) | *The brightest thing in the universe, very far away.* | `#FFB020` `#FF6A00` `#FFE6C2` `#FF8A00` `#FF4A10` `#FFC9B0` |

### CSS Değişkenleri (Celestial)

```css
:root {
  --gradient-comet: linear-gradient(180deg in oklch, #E8F7FF 0%, #2E8BFF 20%, #2A2E9A 40%, #0E1240 60%, #3A3AB0 80%, #0050C8 100%);
  --gradient-orbit: linear-gradient(180deg in oklch, #0B1A5A 0%, #2A4BFF 20%, #8FB8FF 40%, #E9E4FF 60%, #9A7BFF 80%, #3A1C8C 100%);
  --gradient-andromeda: linear-gradient(180deg in oklch, #7A1FFF 0%, #F05AC8 20%, #4A0A6A 40%, #140A24 60%, #6E1FD6 80%, #E2A6FF 100%);
  --gradient-parallax: linear-gradient(180deg in oklch, #1B0B3A 0%, #5B2BD6 20%, #B79CFF 40%, #FFE3F5 60%, #FF7AC8 80%, #6A1A7A 100%);
  --gradient-redshift: linear-gradient(180deg in oklch, #6A5A7A 0%, #F4F2F8 20%, #B8B0C8 40%, #FF6A8A 60%, #FF1A7A 80%, #6A3A9A 100%);
  --gradient-pulsar: linear-gradient(180deg in oklch, #1A0030 0%, #FF2E88 20%, #FFB3D9 40%, #FFFFFF 60%, #6AE0FF 80%, #0040FF 100%);
  --gradient-stardust: linear-gradient(180deg in oklch, #FFD6F0 0%, #C084FC 20%, #3B82F6 40%, #FDE68A 60%, #FB7185 80%, #4C1D95 100%);
  --gradient-supernova: linear-gradient(180deg in oklch, #FFEDE0 0%, #FF5A1F 20%, #E8001C 40%, #5A0820 60%, #C8102E 80%, #FF8A00 100%);
  --gradient-flare: linear-gradient(180deg in oklch, #FF3D2E 0%, #FF8A1F 20%, #FFD24A 40%, #FFF7E0 60%, #FF9AC8 80%, #B8146A 100%);
  --gradient-quasar: linear-gradient(180deg in oklch, #FFB020 0%, #FF6A00 20%, #FFE6C2 40%, #FF8A00 60%, #FF4A10 80%, #FFC9B0 100%);
}
```

---

## GR8R Studio · Color Lab

Tüm paletler `180°` doğrusal (linear) gradyan ve `OKLAB` renk uzayı kullanır.

| # | Palet | Etiket | Dosya | Durak | Ana Renk Kodları |
| :-: | :--- | :-: | :--- | :-: | :--- |
| 01 | **Afterglow** | `SUNSET` | [afterglow.jpeg](./afterglow.jpeg) | 4 | `#1A0B2E` (0%) · `#7B2FF7` (33%) · `#F5576C` (67%) · `#FFC371` (100%) |
| 02 | **Abyss** | `DEEP` | [abyss.jpeg](./abyss.jpeg) | 3 | `#020617` (0%) · `#0B3D91` (50%) · `#00D4FF` (100%) |
| 03 | **Neon Tokyo** | `NEON` | [neon-tokyo.jpeg](./neon-tokyo.jpeg) | 4 | `#0D0221` (0%) · `#FF2A6D` (33%) · `#7A5CFF` (67%) · `#05D9E8` (100%) |
| 04 | **Molten** | `HEAT` | [molten.jpeg](./molten.jpeg) | 4 | `#1B0000` (0%) · `#B3001B` (33%) · `#FF6A00` (67%) · `#FFD000` (100%) |
| 05 | **Matcha** | `EARTH` | [matcha.jpeg](./matcha.jpeg) | 3 | `#0F2A1D` (0%) · `#3E7B4F` (50%) · `#C9E4A6` (100%) |
| 06 | **Lavender Fog** | `SOFT` | [lavender-fog.jpeg](./lavender-fog.jpeg) | 3 | `#F3E8FF` (0%) · `#B69CFF` (50%) · `#4C2A85` (100%) |
| 07 | **Ocean Glass** | `FRESH` | [ocean-glass.jpeg](./ocean-glass.jpeg) | 3 | `#E0FFF7` (0%) · `#2DD4BF` (50%) · `#0E4F5C` (100%) |
| 08 | **Rose Gold** | `LUXE` | [rose-gold.jpeg](./rose-gold.jpeg) | 4 | `#FFF1EB` (0%) · `#F2A7A0` (33%) · `#A0525C` (67%) · `#3B1820` (100%) |

### CSS Değişkenleri (Color Lab)

```css
:root {
  --gradient-afterglow: linear-gradient(180deg in oklab, #1A0B2E 0%, #7B2FF7 33%, #F5576C 67%, #FFC371 100%);
  --gradient-abyss: linear-gradient(180deg in oklab, #020617 0%, #0B3D91 50%, #00D4FF 100%);
  --gradient-neon-tokyo: linear-gradient(180deg in oklab, #0D0221 0%, #FF2A6D 33%, #7A5CFF 67%, #05D9E8 100%);
  --gradient-molten: linear-gradient(180deg in oklab, #1B0000 0%, #B3001B 33%, #FF6A00 67%, #FFD000 100%);
  --gradient-matcha: linear-gradient(180deg in oklab, #0F2A1D 0%, #3E7B4F 50%, #C9E4A6 100%);
  --gradient-lavender-fog: linear-gradient(180deg in oklab, #F3E8FF 0%, #B69CFF 50%, #4C2A85 100%);
  --gradient-ocean-glass: linear-gradient(180deg in oklab, #E0FFF7 0%, #2DD4BF 50%, #0E4F5C 100%);
  --gradient-rose-gold: linear-gradient(180deg in oklab, #FFF1EB 0%, #F2A7A0 33%, #A0525C 67%, #3B1820 100%);
}
```
