# The Accountant’s Workflow

```mermaid
graph LR
  Capture --> Processing
  Processing --> Reporting
  Reporting --> Processing
  Reporting --> Decisions
```

The purpose of this document is to describe what accountant’s actually do when creating reports. Most of this work is hidden from the end users of the financial information and is often not considered by developers despite it being an essential part of the workflow. Therefore, this document goes through the four main steps of the accountant’s workflow, from capturing raw data and turning it into decisions.

### Capture

“Capture” is the conversion of an event into a financial transaction. This has historically involved a lot of data entry, but is becoming more and more automated as various services grow integrations with each other.

An “event” is something like “the business bought pens for $10”. The “transaction” is the actual debits and credits that record that. The debits and credits will be recorded into various accounts that represent a piece of a business.

The actual process of recording the transaction involves a bit of judgement and is often a time sink. When encountering an invoice, the accountant must make a decision on what account to record it into. 

To the outsider, it might seem like a reasonably simple task: Pick an account from a list, but that ends up being difficult in a number of cases, such as:

- Five years ago, a new controller came in and refactored the chart of accounts with a new set of account codes. The old codes still exist though and are always in the list of accounts
- There are 200 accounts with some with pretty similar names: does this go into “office expenses” or “office supplies”?
- This invoice is for legal expenses and we haven’t paid a lawyer before, so I need to create a new account. I realize a few weeks later that we actually did have a legal expenses account already, so now we have two.

These are all common stories that cause the actual bookkeeping portion of the job to take a lot of work, and as you can see some of those problems compound each other and make the chart of accounts a messy place to work with. However, the accountant has a few heuristic tools that help aid this:

- When picking an account, the accountant might rely on which account currently has a balance. If there are similar accounts, and one has a balance and one does not, that is a sign that we’re using this account for something in the current year, and therefore should continue using it now.
- Accountants also rely on the [account number](Glossary%20716f36cea948429a9f50f670274182d3.md) a lot as well. It is something about a four or five digit number that sticks in the head. Good accountants can say “oh, that invoice should be coded to 5815” off the top of their head.
- Account numbering schemes help find items in the list. Expenses generally start with 5, so the accountant knows they need to scroll down to the ‘5’s in the list

### Reporting

Skipping ahead, the reporting stage of accounting is *summarizing* the recorded financial information. “Creating” a report now involves querying the database for the information that we care about, adding all the balances up, and exporting it (whether it is exporting it to the screen, an excel file, paper, etc).

Examples of reports:

- Income statement (also called Profit and Loss): A summary of revenue and expenses over a *period of time*.
    - This is an additive statement: four quarterly income statements added together is the same as an annual income statement
- Balance sheet: A snapshot of assets, liabilities and equity at *a point in time*. This tells you the state of the company on a specific date.
    - These are not additive: if I have $100 in cash yesterday and today, adding those days together would say that I have $200 in cash, which is not true.
- Cash flow statement: a summary of *changes in [cash](https://www.notion.so/ec4a0ac7b3194f2098814b7d30e52bc4)* over a period of time. They usually state the cash at the beginning of the period, the cash at the end, and what happened in the period to get from point A to point B.

### Processing and Feedback

The act of summarizing will often provide information to the accountant to further refine the summarized information. This is a key concept that is often ignored by non-accountants: reports like the balance sheet are not reports that are created with a click of a button. Creating and reviewing it is a necessary step to decide whether it is correct or not.

What does it mean for a report to be “correct”? It is often a significant judgement call and not something the computer can easily do itself. Even if the balance sheet balances (it sums to 0), that does not mean it is correct. Instead, the accountant asks questions like:

- Are the balances correctly categorized? Should some be moved to other accounts?
- Are there *missing* balances? Have all transactions been recorded?
- Are the balances accurate? Do the cash balances match our bank account?

Often, the accountant’s review will be accompanied alongside the prior period report: the accountant would review the 2022 balance sheet alongside the 2021 balance sheet and note differences:

- Which balances have increased or decreased? Does this make sense?
- For a balance that has not changed, does that make sense? Did we expect it to change?

Some of these will be able to be automated and solved by a computer, but not everything. Because accounting is a secondary function of a business (the purpose of the business is to sell widgets, not complete accounting), most of the data about the business lives outside the system. Again, this is improving, but it will never be 100%. The integrations might be able to tell us our sales revenue for the year without effort, but will never be able to know that we took out a new loan that needs to be recorded as a liability, or that we just signed a contract that committed us to buy something that hasn’t gone through our system yet.

### Decisions

At this point, once the reports have been refined with feedback, the statements can be analyzed and used by decision makers to make decisions about their business.