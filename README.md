# Продуктовый аудит маркетплейса и оценка A/B-теста | Marketplace Product Audit & A/B Test

👉 **[Открыть тетрадку с интерактивными графиками (nbviewer) / Open interactive notebook](https://nbviewer.org/github/DMElise/marketplace_analysis_and_ab_test/blob/main/marketplace_analysis_and_ab_test.ipynb)**

---

## 🇷🇺 Русский

### О проекте
Исследование маркетплейса из двух этапов:
1. **Диагностика продукта и юнит-экономики (2024):** анализ каналов привлечения (`LTV`, `CAC`, `ROI` на горизонте 30–90 дней), ассортимента, сегментов базы и воронок оплаты (`44 151` пользователей, `31 357` заказов).
2. **Оценка A/B-теста (2025):** проверка гипотезы о выдаче приветственного бонуса новым пользователям из убыточного канала **TikTok** и аудит дизайна эксперимента.

### Стек и методы
`Python` (`Pandas`, `NumPy`, `SciPy`, `Statsmodels`, `Matplotlib`, `Seaborn`, `Plotly`), когортный анализ, сегментация, Z-тест, бутстрэп, расчёт `Post-hoc MDE`, выравнивание когорт в 5-дневном окне атрибуции.

### Ключевые результаты
* **Юнит-экономика (2024):** 5 из 6 каналов окупаются до 90-го дня (лидеры — **Affiliate** с `ROI 180–420%` и **SEO**). Сегмент `regular` (`17,6%` базы) приносит `69,7%` выручки. Канал **TikTok** убыточен (`ROI ≈ -90%`, `CAC` до `24 000 руб.`): `64,15%` новичков уходят сразу после регистрации.
* **Итоги A/B-теста (TikTok):** приветственный бонус увеличил общую конверсию в 6,8 раза (с `1,32%` до `8,93%`, `p < 0.0001`), 5-дневную конверсию — почти в 5 раз (с `0,74%` до `3,61%`), а `ARPU` — на `+908%` без падения среднего чека (`AOV`).
* **Аудит методологии:** отсутствие предварительного расчёта `MDE` (`+121,8%` при `power=80%`) (исходя из ТЗ), отсутствие окна атрибуции в дизайн-документе  (исходя из ТЗ) и нестабильность трафика TikTok по неделям.

---

## 🇬🇧 English

### Overview
Product analytics case study for an e-commerce marketplace covering two stages:
1. **Product & Unit Economics Audit (2024):** cohort analysis of acquisition channels (`LTV`, `CAC`, `ROI` over 30–90 days), product assortment, user segmentation, and payment funnels (`44,151` users, `31,357` orders).
2. **A/B Test Evaluation (2025):** impact assessment of a welcome bonus on first-purchase conversion for new users acquired via **TikTok**, alongside an experimental design audit.

### Tech Stack & Methods
`Python` (`Pandas`, `NumPy`, `SciPy`, `Statsmodels`, `Matplotlib`, `Seaborn`, `Plotly`), cohort analysis, segmentation, Z-test for proportions, bootstrap confidence intervals, post-hoc `MDE` calculation, 5-day attribution window alignment.

### Key Findings
* **Unit Economics (2024):** 5 out of 6 channels break even within 90 days (led by **Affiliate** at `180–420% ROI` and **SEO**). The `regular` segment (`17.6%` of users) generates `69.7%` of total revenue. **TikTok** is unprofitable (`ROI ≈ -90%`, `CAC` up to `24,000 RUB`), with `64.15%` of users churning immediately after sign-up.
* **A/B Test Results (TikTok):** the welcome bonus boosted overall conversion by 6.8x (`1.32%` → `8.93%`, `p < 0.0001`), 5-day conversion by ~4.9x (`0.74%` → `3.61%`), and `ARPU` by `+908%` with no drop in `AOV`.
* **Methodology Audit:** missing pre-test `MDE` power analysis (`+121.8%` at `80%` power) (as to technical requirements), lack of a fixed attribution window in the design doc (as to technical requirements), and weekly traffic volatility in TikTok.

---
📂 **Full Notebook:** [`marketplace_analysis_and_ab_test.ipynb`](./marketplace_analysis_and_ab_test.ipynb)

