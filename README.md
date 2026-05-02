# MiganCore Community — Open Ecosystem

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> **Community-contributed templates, tools, datasets, and SOUL variants for the MiganCore ecosystem.**

Repo ini adalah bagian dari strategi Open Core Tiranyx. Isinya 100% komunitas: personality templates, custom tools, domain-specific SOUL.md variants, open datasets, dan benchmarks.

---

## 📁 Struktur

```
migancore-community/
├── templates/              # Agent personality templates
│   ├── customer_success.yaml
│   ├── research_assistant.yaml
│   └── code_companion.yaml
├── tools/                  # Community-contributed tool adapters
│   └── README.md
├── souls/                  # SOUL.md domain variants
│   ├── SOUL_educator.md
│   └── SOUL_therapist.md
├── datasets/               # Open training datasets
│   └── README.md
└── evals/                  # Community benchmarks
    └── README.md
```

---

## 🤝 Cara Berkontribusi

1. Fork repo ini
2. Tambahkan template/tool/dataset ke folder yang sesuai
3. Buat PR dengan deskripsi jelas
4. Review oleh maintainer Tiranyx

### Template Format

Lihat `templates/customer_success.yaml` sebagai contoh. Setiap template harus memiliki:

- `name`: Nama personality
- `description`: Satu kalimat penjelasan
- `soul_variant`: Override dari SOUL.md core
- `tools`: Array tool yang di-enable
- `voice`: Tone & style guidelines

---

## 📜 Lisensi

MIT License — bebas dipakai, dimodifikasi, dan didistribusikan tanpa attribution (tapi attribution dihargai!).

Lihat [LICENSE](LICENSE) untuk detail.

---

## 🔗 Links

- 🧬 **Core Engine:** [github.com/tiranyx/migancore](https://github.com/tiranyx/migancore)
- 🌐 **Platform:** [migancore.com](https://migancore.com)
- 🏠 **Project Owner:** [tiranyx.com](https://tiranyx.com)
