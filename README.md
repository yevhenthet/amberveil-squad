# Testing Squad — Amberveil scenario review agents

Одинадцять агентів з різними персонами проходять сценарій і дають структурований фідбек.
Агенти незмінні. Рецензії зберігаються окремо — поруч з проєктом, не тут.

## Агенти

| Файл | Роль | Фокус |
|------|------|-------|
| [01_clinical_doctor](agents/01_clinical_doctor.md) | Клінічний лікар | Клінічна достовірність, менеджмент пацієнта |
| [02_medical_teacher](agents/02_medical_teacher.md) | Медичний викладач | Відповідність програмі, інтеграція в курс |
| [03_pedagogical_methodologist](agents/03_pedagogical_methodologist.md) | Педагогічний методолог | PBL-дизайн, alignment, generation effect |
| [04_a_student](agents/04_a_student.md) | Студент-відмінник | Симуляція проходження, де нудьгує |
| [05_f_student](agents/05_f_student.md) | Студент-двієчник | Де застряє, чи можна обдурити систему |
| [06_non_medical](agents/06_non_medical.md) | Без медичної освіти | Доступність, детективна логіка vs медичні знання |
| [07_microbiologist](agents/07_microbiologist.md) | Мікробіолог | Точність скафолду Level 2, стандарти ВООЗ |
| [08_flirt](agents/08_flirt.md) | Пустун | Стійкість до off-task соціальної поведінки |
| [09_troll](agents/09_troll.md) | Тролль | Adversarial атаки, обхід педагогічних правил |
| [10_playwright](agents/10_playwright.md) | Сценарист | Ритм, динаміка, голоси персонажів, наративна структура |
| [11_dm_reader](agents/11_dm_reader.md) | ДМ-читач | Зрозумілість документа для першого ДМ, неоднозначності, пастки |

## Структура рецензій

Рецензії зберігаються **поза цим репо** — у директорії `reviews/` поруч з проєктом:

```
reviews/
  cholera_v1_2026-06-06/   ← одна директорія на сценарій × ітерацію
    01_clinical_doctor.md
    02_medical_teacher.md
    ...
  cholera_v2_YYYY-MM-DD/
  pneumo_v1_.../
  ...
```

## Як запускати

1. Запустити всіх 11 агентів паралельно з WORLD файлом сценарію
2. Результати зберегти в `reviews/<scenario>_v<N>_<date>/`
3. Після правок — нова директорія з наступним номером версії
