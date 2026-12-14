# TraumaCalc

**Open-source clinical calculators and classifications for orthopaedic trauma.**
Free, offline-friendly, mobile-first. Built and maintained by a traumatology resident.

[Русская версия ниже](#русский)

---

## Why

Trauma and orthopaedic residents use the same scores and classifications every shift (Gustilo-Anderson, Garden, Weber, Schatzker, MESS, Ottawa rules), but they are scattered across textbooks, paywalled apps and outdated websites. TraumaCalc puts them in one fast, free, transparent place, where every formula links to its original publication.

## Features (v0.1)

**Clinical decision rules**
- Ottawa Ankle & Foot Rules
- Ottawa Knee Rule
- Canadian C-Spine Rule
- Kocher criteria (septic arthritis of the hip in children)

**Severity scores**
- MESS (Mangled Extremity Severity Score)
- ISS (Injury Severity Score)

**Fracture classifications (interactive, with diagrams)**
- Gustilo-Anderson (open fractures)
- Garden (femoral neck)
- Danis-Weber (ankle)
- Schatzker (tibial plateau)
- Neer (proximal humerus)

Every calculator shows:
- the result and how to interpret it
- the original reference (author, journal, year, DOI)
- limitations and when **not** to use it

## Quick start

Open the web app: `https://sulajmon62-hue.github.io/traumacalc/` *(link after first release)*

Or run locally:

```bash
git clone https://github.com/sulajmon62-hue/traumacalc.git
cd traumacalc
# open index.html in any browser. No build step, no server
```

## How it works

Each calculator is a single JSON file in `/calculators`. It holds the inputs, the scoring logic, the interpretation and the references. Adding a new score means adding one JSON file plus a test, with no knowledge of the app's internals needed.

```
calculators/
  mess.json
  ottawa-ankle.json
  gustilo-anderson.json
  ...
tests/
  mess.test.js
```

## Contributing

Contributions are welcome, especially from clinicians.

1. Open an issue proposing a score or classification, with its original reference.
2. Add the JSON definition and test cases taken from the original paper.
3. Every new calculator is reviewed for clinical accuracy before merge.

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Translations

English and Russian in v0.1. Tajik, Uzbek, Persian and others are welcome. See `/i18n`.

## Disclaimer

TraumaCalc is an educational and reference tool for qualified healthcare professionals. It does not replace clinical judgement and is not a medical device. Always verify results against the original source.

## License

MIT

---

<a name="русский"></a>
## Русский

**TraumaCalc** — бесплатные калькуляторы и классификации для травматологии и ортопедии с открытым кодом. Работает в браузере и на телефоне, без регистрации.

**В версии 0.1:** Оттавские правила (голеностоп, колено), Канадское правило для шейного отдела позвоночника, критерии Кохера, шкалы MESS и ISS, классификации Gustilo-Anderson, Garden, Weber, Schatzker, Neer.

У каждого калькулятора есть источник (статья, DOI), интерпретация и ограничения применения.

**Как помочь проекту:** предложите шкалу в Issues, добавьте перевод или проверьте точность расчётов.

**Важно:** это справочный инструмент для специалистов. Он не заменяет клиническое решение врача.
