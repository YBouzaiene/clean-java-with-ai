# 0001: Store money as whole cents

## Context
The shop adds prices and discounts. `double` cannot hold values such as 0.10 exactly.

## Decision
All amounts are whole cents in a `long`, inside a `Money` record.

## Reasons
- Sums are exact.
- A type of its own stops us from mixing amounts with other numbers.

## Consequences
- We convert to euros only when we show a value.
- Percent discounts need a rounding rule.
