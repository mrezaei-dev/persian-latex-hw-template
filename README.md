# persian-latex-hw-template

A clean, ready-to-use Persian **XeLaTeX (`xepersian`)** homework and report template for university assignments, featuring bundled Persian fonts, custom colored callout boxes (`tcolorbox`), bibliography support (`BibTeX`), and sample code listings (`C`, `C++`, `MATLAB`, `Python`).

## Structure

- `main.tex` — Main document entry point
- `titlepage.tex` — Customizable title page (logo, university, course, student table)
- `Settings.tex` — Custom `tcolorbox` environments (`phbox`, `phboxr`, `phboxb`, `phboxg`, `phboxp`, etc.) and spacing
- `bibliography.bib` — Sample BibTeX references
- `font/` — Bundled Persian fonts (`IRLotus.TTF`, `IranNastaliq.ttf`)
- `img/Logo.png` — Title page logo placeholder
- `code/` — Sample source files (`Source.c`, `Source.cpp`, `Source.m`, `Source.py`)

## How to Use

1. Clone or download this repository (or upload it as a ZIP to **Overleaf**).
2. In Overleaf, set the compiler to **XeLaTeX** (`Menu → Compiler → XeLaTeX`).
3. Edit `titlepage.tex` with your course name, full name, student ID, and date.
4. To change the title page logo, place your new image inside the `img/` folder with the exact same filename (`Logo.png`).
5. Write your homework content in `main.tex` and compile twice:

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

---

<div dir="rtl">

## توضیحات فارسی

یک **قالب آماده LaTeX فارسی** (با `xepersian` / `XeLaTeX`) برای نوشتن تمرین‌ها، گزارش‌ها و تحقیقات دانشگاهی؛ شامل فونت‌های فارسی، باکس‌های رنگی سفارشی (`tcolorbox`)، مراجع (`BibTeX`) و نمونه نمایش کد (`C`, `C++`, `MATLAB`, `Python`).

### ساختار فایل‌ها

- `main.tex` — فایل اصلی سند
- `titlepage.tex` — صفحه عنوان قابل ویرایش (لوگو، نام دانشگاه، نام درس و جدول مشخصات)
- `Settings.tex` — تنظیمات فاصله خطوط و باکس‌های رنگی آماده (`تمرین`، `نکته`، `انگیزه`، `هدف`، `جمع‌بندی` و ...)
- `bibliography.bib` — فایل مراجع BibTeX
- `font/` — فونت‌های فارسی (`IRLotus.TTF` و `IranNastaliq.ttf`)
- `img/Logo.png` — لوگوی صفحه عنوان
- `code/` — فایل‌های نمونه کد (`Source.c`, `Source.cpp`, `Source.m`, `Source.py`)

### نحوه استفاده

1. این ریپوزیتوری را دانلود کنید یا مستقیم در **Overleaf** آپلود کنید.
2. در Overleaf کامپایلر را روی **XeLaTeX** قرار دهید (`Menu → Compiler → XeLaTeX`).
3. مشخصات درس، نام، شماره دانشجویی و تاریخ را در `titlepage.tex` ویرایش کنید.
4. اگر می‌خواهید لوگوی صفحه عنوان را تغییر دهید، تصویر جدید را در همان پوشه `img/` و با همان نام دقیق (`Logo.png`) قرار دهید.
5. محتوای تمرین خود را در `main.tex` بنویسید و کامپایل بگیرید.

</div>

## License

This project is licensed under the [MIT License](LICENSE).
