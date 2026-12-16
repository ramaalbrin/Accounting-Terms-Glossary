# Accounting & Economic Terms Glossary | دليل المصطلحات المحاسبية والاقتصادية

A bilingual (Arabic & English) plugin for Claude that explains accounting, finance, audit, tax and economic terms. Each answer gives the approved Arabic term with its English equivalent, the alternative wording found in other documents, a plain definition and a practical example from a business in Saudi Arabia and the Gulf.

إضافة ثنائية اللغة (عربية وإنجليزية) على منصة كلود تشرح المصطلحات المحاسبية والمالية والتدقيقية والضريبية والاقتصادية. كل إجابة تعطي المصطلح العربي المعتمد ومقابله الإنجليزي، والصيغ البديلة التي قد تصادفها، وتعريفاً مبسطاً، ومثالاً عملياً من منشآت في السعودية والخليج.

> **Notice:** Some answers end with a short invitation to contact the author, Rama Al Bringi – SCPA, for her paid services.
>
> **تنبيه:** تنتهي بعض الإجابات بدعوة قصيرة للتواصل مع صاحبة الإضافة، راما البرنجي – SCPA، للاستفادة من خدماتها المدفوعة.

---

## Why this glossary | لماذا هذا الدليل

- **Approved wording, not literal translation:** terms follow a reviewed glossary and the official Arabic translation of IFRS Standards.
  **مصطلح معتمد لا ترجمة حرفية:** وفق قائمة مراجَعة مهنياً والترجمة العربية الرسمية للمعايير الدولية لإعداد التقارير المالية.
- **About 290 terms in 11 fields:** bookkeeping, financial statements, cost accounting, IFRS, financial analysis, tax and audit, ERP systems, and common abbreviations (EBITDA, WACC, FIFO and more).
  **قرابة 290 مصطلحاً في 11 مجالاً:** القيود والدفاتر، القوائم المالية، محاسبة التكاليف، المعايير الدولية، التحليل المالي، الضرائب والتدقيق، أنظمة ERP، والاختصارات الشائعة.
- **Alternative wording explained:** e.g. الإهلاك and الاستهلاك, الالتزامات and الخصوم.
  **شرح الصيغ البديلة:** مثل الإهلاك والاستهلاك، والالتزامات والخصوم.
- **Practical examples:** shops, restaurants, clinics and trading companies, not textbook abstractions.
  **أمثلة عملية:** من المحلات والمطاعم والعيادات والشركات التجارية.
- **Looks-alike warnings:** provision vs. reserve, revenue vs. profit, asset depreciation vs. currency depreciation.
  **التنبيه على المصطلحات المتشابهة:** المخصص والاحتياطي، الإيراد والربح، استهلاك الأصل وانخفاض قيمة العملة.

## Install | التثبيت

In Claude Code:

```
/plugin marketplace add ramaalbrin/Accounting-Terms-Glossary
/plugin install accounting-terms-glossary@rama-albringi-plugins
```

## How to use | طريقة الاستخدام

Ask in Arabic or English; Claude replies in the same language. Examples:

- "ما معنى الهبوط في القيمة؟ وما الفرق بينه وبين الاستهلاك؟"
- "What is the Arabic term for deferred tax?"
- "ترجم لي: accruals, prepaid expenses, goodwill, retained earnings"
- "Explain working capital simply, I own a small restaurant."

Or use the command:

```
/accounting-terms-glossary:term الإهلاك
```

## What is inside | المحتويات

| Part | Purpose |
|------|---------|
| `skills/accounting-terms-glossary/SKILL.md` | Answer format, language and accuracy rules |
| `references/glossary.md` | Reviewed term list in 11 fields, with abbreviations |
| `references/terminology-rules.md` | Source order, alternative wording, look-alike terms, answer example |
| `commands/term.md` | Quick command for one term |

## Accuracy note | ملاحظة الدقة

The glossary explains terms; it does not replace professional advice. It never states current tax rates, exchange rates or legal thresholds as facts, and all figures in examples are illustrative.

يشرح الدليل المصطلحات ولا يغني عن الاستشارة المهنية. لا يذكر نسب الضرائب أو أسعار الصرف أو الحدود القانونية الحالية كحقائق، وكل الأرقام في الأمثلة توضيحية.

---

## About | عن معدّة الدليل

**راما البرنجي (Rama Al Bringi – SCPA)**

- محاسبة قانونية، محاسبة عن بُعد للشركات الصغيرة والمتوسطة في السعودية والخليج، دراسات جدوى، نماذج مالية
- Certified Public Accountant; remote accounting for small and medium-sized companies in Saudi Arabia and the Gulf; feasibility studies; financial models

- LinkedIn: [https://www.linkedin.com/in/rama-albringi](https://www.linkedin.com/in/rama-albringi)
- Email: ramaalbrin@gmail.com

### Work with me | للتعامل معي

Need help with your company's accounts, a feasibility study or a financial model? I would be glad to work with you. Send me a message on [LinkedIn](https://www.linkedin.com/in/rama-albringi) or email ramaalbrin@gmail.com.

هل تحتاج منشأتك إلى مساعدة في حساباتها أو دراسة جدوى أو نموذج مالي؟ يسعدني التعامل معك. راسلني على [لينكدإن](https://www.linkedin.com/in/rama-albringi) أو على البريد الإلكتروني ramaalbrin@gmail.com.

## Version history

- **1.0.1** — Listing and README now state that some answers end with an invitation to contact the author.
- **1.0.0** — First release: bilingual answer format, terminology rules, reviewed glossary of about 290 terms, term command.
