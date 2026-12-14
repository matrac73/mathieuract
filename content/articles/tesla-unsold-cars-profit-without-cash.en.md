---
title: "Tesla earns 1.1 billion and burns 2.5: the part played by unsold cars"
summary: "In the first quarter of 2024, Tesla reports a profit but its cash goes down. The gap comes from a rule of the income statement: a product in inventory is not yet an expense."
hook: "Tesla made a profit in early 2024 while watching its cash shrink by more than 2 billion, because a car that is built but not yet sold is paid for right away without counting as an expense."
category: "perspective"
date: "2024-04-23"
written: "2024-04"
readingMinutes: 5
course: "Finance d_Entreprise (1A)"
courseSlug: "finance-d-entreprise-1a"
news:
  title: "Tesla First Quarter 2024 Update"
  source: "Tesla (SEC filing)"
  url: "https://www.sec.gov/Archives/edgar/data/1318605/000095017024046895/tsla-ex99_1.htm"
  date: "2024-04-23"
---

## What Tesla published

On April 23, 2024, Tesla presents its first-quarter accounts. Revenue reaches 21.3 billion dollars and net income 1.14 billion (1.13 billion for the share that goes to its stockholders). Yet the group's cash and investments fall by 2.2 billion in three months, to 26.9 billion. Free cash flow, meaning the money the business produces once investments are paid, is negative by 2.53 billion.

Tesla itself gives the two causes: an inventory increase of 2.7 billion and 1.0 billion of spending on artificial intelligence infrastructure. The first one can be read directly in the volumes. Over the quarter, the group produced 433,371 cars and delivered 386,810. That leaves 46,561 somewhere between the factory and the customer.

```figure
file: fig-1.en.svg
caption: Tesla produced 46,561 more cars than it delivered, and its inventory grew.
scroll: The two volume bars appear one after the other, then the gap lights up in orange and shows up again in the balance sheet inventory.
steps:
- From January to March 2024, Tesla's factories turn out 433,371 cars.
- Over the same period, only 386,810 cars are delivered to customers.
- The gap is 46,561 cars. They have been built, so paid for, but they have not brought anything in yet.
- On the balance sheet, inventory goes from 13.6 to 16.0 billion dollars in three months.
```

## What the course says: a product in inventory is not an expense

My first-year corporate finance course was built on a management game and on quizzes. One of them set up the following situation: "you made 400 products and you sold 350 of them at €500 before tax". The expected answer was that revenue is 350 × 500 = €175,000. Only the products sold count.

What happens to the other 50? The course answers in two steps. First, finished goods inventory is valued at its production cost, not at its selling price. Second, the income statement (the table that measures how much richer the company got over a period) adds to sales a line called "inventoried production", which cancels the manufacturing expense of the products not yet sold.

I extend the example with an assumption of my own: each product costs €300 to make, and everything is paid in cash. The company spent 400 × 300 = €120,000. It collected €175,000. Its cash therefore goes up by €55,000. Its profit, on the other hand, is 175,000 + 15,000 of inventoried production − 120,000 = €70,000. The €15,000 gap is exactly the 50 products in inventory, at €300 each.

```figure
file: fig-2.en.svg
caption: In the course example, profit exceeds cash by the cost of the products left in inventory.
scroll: The product squares fill in as they are sold, while the two tables are completed line by line until the gap appears in orange.
steps:
- The company makes 400 products at €300 each. It pays €120,000 right away.
- It sells 350 of them at €500. It collects €175,000.
- The income statement adds €15,000 of inventoried production, which erases the cost of the 50 unsold products. Profit is €70,000.
- The cash balance has only gained €55,000. The missing €15,000 is in the warehouse, in the form of 50 products.
```

The course drew from this a rule, also asked as a quiz question: if the month's profit is positive, can we say that cash will be positive too? The right answer is "I cannot say anything". The course summary puts inventory inside the working capital requirement (the money tied up by the operating cycle: inventory and customer receivables, minus supplier payables) and asks to keep an eye on its level.

## The same mechanism at 2.7 billion

Tesla follows this logic on another scale. I start from net income, 1.14 billion. I add 1.25 billion of depreciation: it is an expense that lowers profit but, as the course's answer key puts it, "depreciation is not paid out". With no other movement, the business would therefore have generated about 2.4 billion.

Yet the published operating cash flow is only 0.24 billion. Between the two lies the inventory increase: 2.7 billion that left the cash balance for cars and components that do not show up as expenses. The other items, which I obtain by difference, give back about 0.55 billion. There remain 2.77 billion of investments to pay, and we arrive at −2.53 billion.

```figure
file: fig-3.en.svg
caption: From Tesla's net income to its free cash flow, item by item.
scroll: The bars stack up like a staircase from net income, rise with depreciation, then drop with inventory and again with investments.
steps:
- Tesla reports net income of 1.14 billion dollars.
- Depreciation, 1.25 billion, lowers profit without any money going out. It is added back.
- The inventory increase takes away 2.7 billion. The other items give back 0.55. Only 0.24 billion is left from operations.
- Investments cost 2.77 billion. Free cash flow falls to −2.53 billion.
```

The calculation gives a simple reading. The inventory increase, 2.7 billion, is larger than the 2.53 billion hole. If Tesla had delivered as much as it produced, all else being equal, its free cash flow would have been roughly zero instead of strongly negative, despite the billion devoted to artificial intelligence.

## What inventory does not say

Inventory is not a loss. In the course example, the 50 products will be sold the following month and the gap will close. For Tesla, the whole car inventory amounts, by its own indicator, to 28 days of sales. With 26.9 billion in cash, the group can wait.

But the accounting rule rests on an assumption: inventory is worth what it cost because it will be sold for more. The income statement does not say whether these cars will go at the planned price, nor why they were not delivered. Tesla mentions the production ramp of the updated Model 3 in Fremont and factory shutdowns in Berlin. If part of the gap comes from weaker demand, prices will have to come down, and it is then the profit of the following quarters that will carry the mark.

I keep the instruction from the course: profit and cash answer two different questions, and it is the change in inventory that bridges the two. This quarter, it said more than the profit did.

## Sources

- [Tesla, First Quarter 2024 Update (exhibit 99.1 filed with the SEC)](https://www.sec.gov/Archives/edgar/data/1318605/000095017024046895/tsla-ex99_1.htm)
- [Electrek, "Tesla (TSLA) releases Q1 2024 results", April 23, 2024](https://electrek.co/2024/04/23/tesla-tsla-q1-2024-results/)
