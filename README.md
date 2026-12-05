# TAAKAD (تأكّد): a multilingual AI scam verification system

**Author:** Shadi Al Hroub

**Status:** live on the App Store and Google Play. This repository is a research showcase. It documents the method, the evaluation and a sample of the data. The production source code is private.

## The problem

Scams cross borders and languages: the same fraud reaches people in the Gulf, the wider Arab region, Europe, North America and Australia, often in the victim's second language. Many protection tools were built for English, rely on reputation lists alone, or simply tell the user that something is "suspicious" without saying why. A person who receives a message, a link, a phone number or a news claim needs a clear answer in their own language: **is this a scam, is it safe, or is there not enough evidence to say?**

## What the system does

A user pastes or shares a message, a link, a phone number, an image, a news claim or a company name. The system returns a verdict (`scam`, `suspicious`, `safe` or `unknown`), the reason in plain language, and the safe next action, in the user's language.

The app is available in **10 languages**: Arabic, English, French, German, Italian, Spanish, Dutch, Swedish, Danish and Turkish. The knowledge catalog covers **27 countries** across the Gulf, the Arab region, Europe, North America and Australia.

The work combines three parts:

1. **A large language model guided by a curated knowledge catalog.** The catalog describes how scams work, country by country, in Arabic and English. It now holds **141 scam frames** across **27 countries** and **12 scam patterns** (banking, government impersonation, investment, jobs, shopping and delivery, account takeover, romance, prizes, seasonal, recovery, diaspora and tactics).
2. **Retrieval instead of a giant prompt.** The first version sent the whole catalog (about 124,000 tokens) with every check. The current engine sends a fixed core of about **19,000 tokens** plus only the segments a given check needs (at most 16,000 more tokens): the user's country, the country of any entity named in the input, the engine for the check type, two to four scam patterns selected by multilingual keyword matching, and a lexicon for inputs that are neither Arabic nor English.
3. **A database of official indicators.** Domains and phone numbers published by government agencies and financial regulators are matched exactly, before the model is called. A match is answered without calling the model at all, which removes both the latency and the cost of a model call. The database holds **15,059 official indicators** (measured 5 December 2026).

## Method: weekly catalog issues

The catalog is updated in weekly issues. Each issue collects new warnings from official sources, writes new scam frames when a pattern is not yet covered, and adds the literal indicators to the database. The full procedure, including how data transfer is verified and why some items are deliberately excluded, is in [METHODOLOGY.md](METHODOLOGY.md).

This repository includes the five most recent issues:

| Issue | Date | New frames | New official indicators |
|---|---|---|---|
| [17](catalog-issues/issue-17_2026-11-07.md) | 7 Nov 2026 | 2 | 991 |
| [18](catalog-issues/issue-18_2026-11-15.md) | 15 Nov 2026 | 5 | 1,095 |
| [19](catalog-issues/issue-19_2026-11-21.md) | 21 Nov 2026 | 4 | 1,075 |
| [20](catalog-issues/issue-20_2026-11-28.md) | 28 Nov 2026 | 3 | 1,134 |
| [21](catalog-issues/issue-21_2026-12-03.md) | 3 Dec 2026 | 2 | 822 |
| **Total** | | **16** | **5,117** |

## Evaluation

The model is evaluated on a hand reviewed **golden set of 80 synthetic cases** (40 Arabic, 25 English, and cases in Turkish, German, French and Spanish; messages, links, numbers, news, companies and investments; including 10 deliberate "traps" that look like the opposite of their true verdict). The comparison of four configurations, the cost per check, and the rule that a new catalog issue must not change any verdict are in [EVALUATION.md](EVALUATION.md).

Headline results:

* **75 of 80** verdicts correct (**74 of 74** when the six number cases that depend on the live database are excluded), with the language of the reply correct in 80 of 80.
* The same retrieval design run with a smaller model scored 66 of 80, and a low cost model from another provider scored 47 of 80, mostly by sliding to "suspicious" when the answer was clear.

## Research directions

* **Grounding a language model in official sources** for a high stakes classification task, and measuring when the grounding changes the verdict.
* **Retrieval for multilingual, country specific knowledge**: how much of a 124,000 token catalog a model actually needs per query, and what is lost when it is trimmed.
* **Honest uncertainty**: treating "unknown" as a correct answer rather than a failure, so that a verdict keeps its meaning.
* **Low resource safety in Arabic dialects and diaspora languages**, where scams are documented but labelled data is scarce.

## Principles

* **Privacy first.** No user names, contacts or call logs are collected to build caller identification. The system answers "can I trust this?", not "who is this?".
* **A verdict is never softened automatically** because a number or link "turned out fine" once; scammers rotate and launder their identifiers.
* **Every claim carries its measurement.** Internal records separate what was measured from what was not.

## Repository contents

```
README.md               this file
LICENSE.md              CC BY 4.0 for the written content
METHODOLOGY.md          how a weekly catalog issue is produced
EVALUATION.md           golden set, model comparison, regression rule
catalog-issues/         issues 17 to 21 (frames in Arabic, summaries in English)
data/
  indicator-counts.csv      new indicators per issue and source
  sample-indicators.csv     60 example indicators with their official source links
  golden-set-sample.jsonl   10 example cases from the 80 case golden set
```

## License and citation

The written content is licensed under [CC BY 4.0](LICENSE.md). Please cite as:

> Al Hroub, S. (2026). *TAAKAD: a multilingual AI scam verification system. Research showcase.*

---

<div dir="rtl">

## ملخص بالعربية

**تأكّد** نظام عالمي يعتمد على الذكاء الاصطناعي لكشف الاحتيال، يعمل بعشر لغات ويغطي 27 دولة. يرسل المستخدم رسالة أو رابطاً أو رقماً أو صورة أو خبراً، فيأتيه حكم واضح بلغته: احتيال، أو مشبوه، أو آمن، أو غير معروف. ومع الحكم السبب والتصرف الآمن.

يقوم النظام على ثلاثة أجزاء:

1. نموذج لغوي يوجّهه كتالوج معرفي فيه 141 إطار احتيال في 27 دولة.
2. استرجاع ذكي يرسل إلى النموذج ما يحتاجه كل فحص فقط، بدل إرسال الكتالوج كاملاً.
3. قاعدة فيها 15,059 مؤشراً رسمياً، وهي مواقع وأرقام نشرتها جهات حكومية وهيئات رقابة مالية.

يُحدَّث الكتالوج أسبوعياً من المصادر الرسمية. ويُقاس النموذج على مجموعة اختبار من 80 حالة بست لغات، وأصاب فيها 75 من 80.

</div>
