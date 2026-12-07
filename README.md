# Real Estate Installment Calculator | حاسبة أقساط العقارات

A tiny, dependency-free calculator for property installment plans. Single HTML file, works offline, Arabic (RTL) interface.

حاسبة بسيطة لأقساط العقارات في ملف HTML واحد من غير أي مكتبات. بتشتغل أوفلاين وبواجهة عربية.

## Features | المميزات

- Monthly installment, down payment, total interest, and total paid
- Supports interest-free plans (common with Egyptian developers) and plans with interest
- One-click copy of the result to share on WhatsApp
- Light and dark mode, mobile friendly

- القسط الشهري والمقدم وإجمالي الفوايد وإجمالي المدفوع
- بتدعم التقسيط من غير فوايد أو بفايدة
- زر لنسخ النتيجة وإرسالها على واتساب
- وضع فاتح وداكن ومناسبة للموبايل

## Usage | الاستخدام

1. Download or clone the repo.
2. Open `index.html` in any browser.

```bash
git clone https://github.com/<your-username>/real-estate-installment-calculator.git
```

## Formula | المعادلة

- Interest-free: `monthly = (price - down payment) / number of months`
- With interest: standard amortization, `monthly = P * r / (1 - (1 + r)^-n)` where `r` is the monthly rate and `n` is the number of months.

## Disclaimer

Figures are estimates only and do not replace the official payment schedule from the developer or bank.

## Contributing | المساهمة

Pull requests are welcome. Ideas: quarterly/yearly payments, delivery payment, English interface, exporting a PDF payment schedule.

أي مساهمة مرحب بيها. أفكار: أقساط ربع سنوية، دفعة استلام، واجهة إنجليزي، تصدير جدول السداد PDF.

## License

MIT
