<!-- beyin:basla -->
# OpenMontage

- **Amaç:** Açık kaynak video üretim ajan sistemi (upstream çatalı).
- **Teknoloji:** Python (pydantic, jsonschema), Remotion (`remotion-composer`), çok ajanlı yönlendirme dosyaları
- **Çalıştırma:** Önce `AGENT_GUIDE.md`; `pip install -r requirements.txt`; ayrıntı README'de.
- **Deploy:** Sunucu dağıtımı yok; yerel/ajan aracı. Upstream ile uyumu koru (`upstream` remote).
- **Kurallar:**
  - ZORUNLU: her işe başlamadan `AGENT_GUIDE.md` oku — yönlendirme kuralları orada.
  - Çatal olduğu için gereksiz yeniden biçimlendirme yapma.
- **Beyin:** Ortak not defteri: `/root/beyin` (README, proje-indeksi, sunucu-bilgisi, kararlar). Kod yapısı için önce graphify grafiği (`/root/projects/graphify-out/GRAPH_REPORT.md`), tüm dosyaları okuma.
<!-- beyin:bitti -->

# OpenMontage

**MANDATORY: Read [`AGENT_GUIDE.md`](AGENT_GUIDE.md) before responding to ANY user message.**

Do not act on the user's request until you have read AGENT_GUIDE.md.
It contains routing rules that determine your first action based on what the user asked.
Skipping it WILL cause you to take the wrong action.

There are no instructions in this file. All instructions are in AGENT_GUIDE.md.
