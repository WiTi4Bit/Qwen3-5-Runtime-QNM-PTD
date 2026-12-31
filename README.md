# Qwen3-5-Runtime-QNM-PTD

Runtime chat CPU mandiri untuk menjalankan model **Qwen3.5-2B-QNM-PTD** (format kontainer **`QNM1` v3**) yang dikuantisasi dengan metode **QNM PTD WiTi4Bit** — perpaduan **PTD WiTi4Bit** dan **QNM WiTi4Bit** (murni **MSE**, blok 32 elemen `Q4_0`/`Q8_0`, tanpa Hadamard/FWHT).

- **Model (Hugging Face)**: https://huggingface.co/WiTi4Bit/Qwen3.5-2B-QNM-PTD
- **Artikel Penjelasan QNM PTD**: https://www.pokdartik.or.id/artikel/model-qnm-ptd-witi4bit.html
- **Jurnal / DOI (Zenodo)**: https://doi.org/10.5281/zenodo.23921551

## Fitur Utama

- **CPU-only tanpa GPU**: membaca berkas tunggal `model.qnm` (`QNM1` v3) yang sudah memuat `config.json` *text-only*, tokenizer biner `QKV1` (`tokenizer.qnm`), dan payload sejajar 32 byte.
- **Dukungan layout baku `Q4_0` / `Q8_0` / `FP16 raw`**:
  - Norm & kontrol kecil: `F16` (`MODE_RAW`)
  - Parameter SSM / conv / gerbang sensitif: `Q8_0` (`INT8`, 34 byte/blok)
  - Bobot linear & MLP: `Q4_0` murni (`INT4`, 18 byte/blok)
- **Zero-overhead untuk PTD**: pola pembulatan PTD (blok 1-based kelipatan 3 memakai RNE, lainnya Round-Half-Up) selesai saat kuantisasi sehingga runtime cukup membaca skala `f16` dan kode bulat final.

## Clone Repositori

```bash
git clone [https://github.com/WiTi4Bit/Qwen3-5-Runtime-QNM-PTD](https://github.com/WiTi4Bit/Qwen3-5-Runtime-QNM-PTD)
cd Qwen3-5-Runtime-QNM-PTD
```

## Cara Compile

### Linux (GCC — disarankan Ubuntu 22.04+)

Build cepat teroptimasi untuk CPU mesin lokal (`-march=native`):

```bash
gcc -O3 -std=c11 -D_GNU_SOURCE -march=native -pthread \
  qnm_chat.c qnm_runtime.c compute.c \
  -o qnm_chat -lm
```

Bila binary ingin dipakai di komputer Linux x86_64 lain (portabel SSE2):

```bash
gcc -O3 -std=c11 -D_GNU_SOURCE -msse2 -pthread \
  qnm_chat.c qnm_runtime.c compute.c \
  -o qnm_chat -lm
```

### Windows (MinGW-w64 GCC)

```bash
gcc -O3 -std=c11 -msse2 -pthread \
  qnm_chat.c qnm_runtime.c compute.c \
  -o qnm_chat.exe -lm -lws2_32
```

> **Catatan**: bila berkas sumber di repositori hanya satu file (mis. `qnm_chat.c`) atau memakai nama berbeda, sesuaikan daftar file `.c` pada perintah `gcc` di atas.

## Unduh Model

Unduh `model.qnm` dari Hugging Face:

```bash
# Menggunakan huggingface-cli
huggingface-cli download WiTi4Bit/Qwen3.5-2B-QNM-PTD model.qnm --local-dir ./models/Qwen3.5-2B-QNM-PTD
```

Atau unduh langsung dari: https://huggingface.co/WiTi4Bit/Qwen3.5-2B-QNM-PTD

## Menjalankan Chat

### Linux

```bash
./qnm_chat ./models/Qwen3.5-2B-QNM-PTD/model.qnm
```

### Windows

```powershell
.\qnm_chat.exe .\models\Qwen3.5-2B-QNM-PTD\model.qnm
```

## Reproduksi Konversi Model (`quant.py`)

Model dikonversi dari `Qwen/Qwen3.5-2B` memakai `quant.py` (mode bawaan: `--rounding ptd`, murni MSE, tanpa Hadamard/FWHT):

```bash
python3 quant.py /opt/Qwen/Qwen3.5-2B/ /opt/Qwen/Qwen3.5-2B-QNM-PTD
```

## Sitasi

```bibtex
@misc{pokdartik2026_qnm_ptd,
  author       = {Tim Riset Independent Rekayasa AI POKDARTIK},
  title        = {Model QNM PTD WiTi4Bit},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.23921551},
  url          = {[https://doi.org/10.5281/zenodo.23921551](https://doi.org/10.5281/zenodo.23921551)}
}
```

## Lisensi

Hak Cipta POKDARTIK 2026 (`witiai@pokdartik.or.id`). Didistribusikan di bawah lisensi **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** — https://creativecommons.org/licenses/by-nc/4.0/
