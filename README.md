# Muhammad Yusuf Ramadhan — CV

LaTeX source for my one-page CV, tailored to data analyst and data engineering internships.

## Compiled CV

[**Muhammad_Yusuf_Ramadhan_CV.pdf**](./Muhammad_Yusuf_Ramadhan_CV.pdf)

## Source

- `src/main.tex` — content, header, section order, bullets.
- `src/settings.tex` — XeLaTeX/fontspec setup, page geometry, section and list formatting.
- `Makefile` — local and Docker build targets.
- `.github/workflows/build.yml` — build, artifact upload, and PDF commit.

## Requirements

- **XeLaTeX** with `fontspec` (TeX Live or MacTeX).
- **Times New Roman**, or **Liberation Serif** as a metric-compatible fallback. The build also falls back to TeX Gyre Termes in minimal TeX Live containers.
- `make` (optional).
- Docker (optional, for `make docker`).

The CV is A4, one page, and uses real selectable text and links.

## Build

### With Make

```bash
make local
```

This runs XeLaTeX twice and copies `build/Muhammad_Yusuf_Ramadhan_CV.pdf` to the repository root.

### Without Make

```bash
mkdir -p build
xelatex -output-directory=build -jobname=Muhammad_Yusuf_Ramadhan_CV src/main.tex
xelatex -output-directory=build -jobname=Muhammad_Yusuf_Ramadhan_CV src/main.tex
cp build/Muhammad_Yusuf_Ramadhan_CV.pdf .
```

Run XeLaTeX twice so hyperlinks and the PDF outline resolve.

### With Docker

```bash
make docker
```

Uses `texlive/texlive:latest` with XeLaTeX. No local TeX installation is required.

### Clean

```bash
make clean
```

Removes `build/` and the root PDF.

## Template

Adapted from [vityasyyy/curriculum-vitae](https://github.com/vityasyyy/curriculum-vitae) (MIT). The layout and build setup are reused; all CV content is Muhammad Yusuf Ramadhan's.
