# MyLife Ledger

A single-file, animated personal budget dashboard — built around a tight monthly salary, fixed costs, a 7-day high-protein meal plan, and a live expense tracker.

No build step, no dependencies to install, no backend. Open `mylife-ledger.html` in any browser and it just works.

---

## What's inside

**Hero**
A count-up animation to your free-to-spend amount for the month, with an animated pulse (ECG-style) line as a visual metaphor for "budget health."

**Fixed monthly costs**
An itemized ledger of Rent, Transport, Groceries/gas, and Office food, each with a bar that fills in on scroll, sized to its share of your salary.

**The Squeeze**
A bracket chart comparing your estimated food budget range against what's actually left over — makes it obvious at a glance how tight the month is.

**Week at a glance**
Seven day-cards with your rough daily spend. Click any day to expand a full meal-by-meal breakdown (Breakfast/Lunch/Dinner, cost, calories, protein) right inline, with a smooth accordion animation. Fixed-menu days (set every week, no substitutions) are flagged.

**Expense tracker**
Log real expenses as you spend — label, category, amount. Totals, remaining budget, and a progress bar all update live with animated counters. The bar shifts from mint → gold → coral as you approach and then exceed your free budget. Entries persist automatically between sessions (saved in the browser via the app's storage).

---

## Files

```
mylife-ledger.html   ← everything: markup, styles, and logic in one file
```

---

## Customizing it

All the editable numbers live near the top of the `<script>` block and inside the HTML:

| Want to change...              | Where                                                  |
|---------------------------------|---------------------------------------------------------|
| Salary / fixed costs            | `.row` elements in the **Fixed monthly costs** section (`data-amt`, `data-pct`) |
| Free-to-spend budget            | `FREE_BUDGET` constant near the bottom of the script, plus the hero's `countUp(...)` call |
| Food budget min/max range       | `LOW` / `HIGH` constants in the squeeze section script |
| Daily meal plans                | `MEAL_DATA` object — one entry per day, each with `meals`, `cost`, `kcal`, `protein`, and an optional `note` |
| Expense categories              | `CATEGORY_LABEL` object and the `<select id="expCategory">` options |

Every number in the dashboard is estimated — cooking oil, brand, and portion size will shift actual costs and macros.

---

## Running it

Just double-click `mylife-ledger.html`, or open it from your browser's File menu. No server required.

## Deploying it (optional)

To get a shareable link instead of a local file, drop it into any static host:
- **Netlify Drop** — drag the file in, get a URL in seconds, no account needed
- **Vercel** or **GitHub Pages** — a couple more steps, but free and persistent

Note: the expense tracker's saved data is tied to the browser/session it's opened in — it won't sync across devices or hosting swaps.
