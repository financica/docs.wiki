# Intro To Accounting

[Accounting Example](Intro%20To%20Accounting%20d2947d28dcea4840b35e5b578267ef0c/Accounting%20Example%20641514d03c8b47599b8d3bea99415a38.md)

[The Accountant’s Workflow](Intro%20To%20Accounting%20d2947d28dcea4840b35e5b578267ef0c/The%20Accountant%E2%80%99s%20Workflow%2023763bd126a4415ea06fceff7efe5e82.md)

[Multi-Currency Accounting](Intro%20To%20Accounting%20d2947d28dcea4840b35e5b578267ef0c/Multi-Currency%20Accounting%206947103b0b1841c6a586b3a725ad0a91.md)

[Glossary](Intro%20To%20Accounting%20d2947d28dcea4840b35e5b578267ef0c/Glossary%20716f36cea948429a9f50f670274182d3.md)

### Introduction

For those developers working on Financica, it is worthwhile to be able to understand the basics of accounting and bookkeeping.

- Prevent confusion between product design and development, so everyone is on the same page
- Personal development

You might wonder why we are writing documentation ourselves. There exist many online resources to learn bookkeeping and accounting. 

Many guides are aimed at self-employed individuals or small businesses. These guides will likely provide too much information for our purposes and at too low level to provide insight for Financica developers (such as information designed to help accomplish accounting tasks). Other guides are aimed at accounting professionals which are again too detailed, but in a different method. These guides will be dealing with complex situations that are of no value to a Financica developer. Many of the online guides are also out of date, inaccurate, too technical or just plain wrong. 

In order to gain an understanding of how we fit into this industry, it's first necessary to consider what bookkeeping and accounting are.

## What is Accounting?

Most people will have some appreciation of what accounting is, but in the interests of getting everyone on the same page it's worth describing a little further. 

Accounting is the fundamental language of business. Accounting is a translation layer for converting raw data of reality into financial information. It is a method of describing financial information that is used consistently across industries or countries. The [accounting standards](Intro%20To%20Accounting%20d2947d28dcea4840b35e5b578267ef0c/Glossary%20716f36cea948429a9f50f670274182d3.md) tell us what “consistent” means.

“Accounting” is also a broad field that encompasses many different jobs. There is historic-focused accounting (financial reporting) and future-focused accounting (budgeting, forecasting, etc). There is “management” accounting which revolves around determining how much something costs (it’s trickier than you think!). Accounting is also used for reporting results to investors, calculating income for income tax, predicting future results, analysis of past results, etc.

## What is Bookkeeping?

Bookkeeping is the method of *recording* transactions. It generally involves data entry of invoices and other transactions into bookkeeping software. It's the act of creating transactions, creating ledger accounts. 

This is generally a rote role. It is backwards looking, ensuring financial information is up to date. Essentially, this is the creation of data to allow for analysis. Bookkeepers work at [the capture layer](Intro%20To%20Accounting%20d2947d28dcea4840b35e5b578267ef0c/The%20Accountant%E2%80%99s%20Workflow%2023763bd126a4415ea06fceff7efe5e82.md).

## Why do businesses worry about their accounting?

The short answer is that businesses worry about accounting becuase they need to.

Proper accounts are mandatory due to the demands of the *[users of the financial statements](Intro%20To%20Accounting%20d2947d28dcea4840b35e5b578267ef0c/Glossary%20716f36cea948429a9f50f670274182d3.md)*. Most businesses are required to file annual tax returns in which they need to calculate their *net income*, and then their tax owing. To fulfill this requirement, businesses are required to complete their accounting records for the year. If a business wants to borrow money from a bank, in many cases the business will be required to provide financial statements (once or on an ongoing basis)

Public companies, where their shares trade on stock exchanges, are generally required to prepare financial statements on a frequent basis.

### Accounting Industry

It's probably worthwhile having a very high level overview of what the accounting industry is and how it works. As mentioned above, there are many types of accountants:

- Companies *employ* accountants and bookkeepers to complete their internal records
- Companies can contract with *external bookkeepers* to complete their internal accounting as well.
- *Public accounting firms* employ accountants and provide auditing and tax services to other companies
- Some companies will hire accountants who jobs are focused on determining how costs should be allocated around the company, or on tax matters, general consulting, etc.

### Double Entry

One of the fundamental rules of accounting is that every entry has to have an opposing entry that cancels it out. After each transaction, the books should be "balanced", in that they add up to 0. 

Let's illustrate what this means with an example. Let's assume that a company sold a widget for $100, which was paid in cash. Since we have $100 in hand, we know we need to increase our cash account by $100. But also since we sold something as well and have earned money, we need to increase sales revenue by $100. To model our example entry, it looks something like this:

```jsx
Increase Cash            $100
Increase Sales Revenue   $100
```

Of course, this appears to be double counting the $100 we received, since we're adding $200. Accounting solves this through the "accounting equation".

### Accounting Equation

One of the other fundamental rules of accounting solves the previous problem of double counting money by recognizing that there is a **relationship** between assets and the other types of accounts. In its simplest form, the equation is:

```jsx
Assets = Liabilities + Equity
```

This truly is fundamental. If you open any financial statements, no matter how large the company is. For example, see an example of Apple's balance sheet, showing $351,002,000,000 of assets and $351,002,000,000 of liabilities and equity.

![Untitled](Intro%20To%20Accounting%20d2947d28dcea4840b35e5b578267ef0c/Untitled.png)

This relationship makes sense intuitively. We know that because of double entry accounting, we need to change at least two accounts with each transaction, and changing one account necessarily affects the relationship with other accounts. If your business has an increase in cash, there needs to be a relationship. If you had taken out a loan, that would mean an increase in liabilities. If you earned money by selling goods or services, that would mean an increase in equity. If you spent money, that is a decrease in cash and a decrease in equity.

Accountants use more technical language though when talking about transactions. We use "debit" and "credit" for increasing and decreasing

A confusing aspect of this is that debiting an account can mean either an increase or a decrease, depending on the type of the account.

*Debits increase and credits decrease:*

1. Asset
2. Expenses

*Credits increase and debits decrease:*

1. Liabilities
2. Equity
3. Revenue

So, we can express the earlier transaction like this:

```jsx
DR Cash             $100
CR Sales Revenue    $100
```

By convention however, accountants may write this instead. Negative numbers refer always to credits:

```jsx
Cash              $100
Sales Revenue    -$100 or ($100)
```

### Summary

1. Debits and credits must equal each other.
2. Total Assets = Total Liabilities + Total Equity