# Accounting Example

An example to illustrate how some of the pieces of accounting fit together is useful in order to build understanding.

**Background**

Company A is a manufacturer. They buy raw materials, turn them into widgets, then sell them for a profit. They also hire employees that they pay $25/hour. They must collect 13% sales tax on all of their sales as well.

Company B is a retailer. They buy products from Company A and sell them for a profit. They hire employees that they pay $15/hour. They must collect 13% sales tax on all of their sales.

**Example 1:** 

Company A buys $500 of raw materials. It pays 13% sales tax ($65) on that purchase. It bought these on credit. Its employees spend 10 hours to turn that $500 into 10 widgets. It sells the widgets for $100 per unit. It sells these widgets to Company B for $1000 plus 13% sales tax ($130) on credit. It collects the full amount from Company B in cash.

```jsx
Company A's Perspective: 

DR Raw Materials Inventory      $500
DR Sales Tax Receivable         $ 65
CR Accounts Payable            ($565)
*Purchase of raw materials*

DR Finished Product Inventory     $250
	CR Wages Payable               ($250)
Recording wages earned by Company A's employees

DR Finished Product Inventory     $500
	CR Raw Materials Inventory     ($500)

DR Accounts Receivable            $1130
DR Cost of Goods Sold             $ 750
	CR Sales Revenue               ($1000)
	CR Sales Tax Payable           ($ 130)
	CR Finished Product Inventory  ($ 750)
*Selling Widgets to Company B*

DR Cash                           $1130
	CR Accounts Receivable         ($1130)
*Collecting cash from Company B*

DR Accounts Payable               $ 565
	CR Cash                        ($ 565)
*Payment for raw materials*

```

**Example 2:**

Company B buys 10 widgets from Company A on credit for $1000 plus 13% sales tax ($130). It sells these for $120 per unit plus 13% sales tax to its customer for cash. Its employees work for 5 hours to sell them. Company B pays Company A for its widgets.

```jsx
Company B's Perspective:

DR Inventory                       $1000
DR Sales Tax Receivable            $ 130
	CR Accounts Payable             ($1130)
*Buying products from Company A*

DR Cash                            $1356
DR Cost of Goods Sold              $1000
	CR Sales Revenue                ($1200)
	CR Inventory                    ($1000)
	CR Sales Tax Payable            ($ 156)
*Selling products to customers*

DR Wages Expense                   $  75
	CR Wages Payable                ($  75)
*Recording wages owed to employees*

DR Accounts Payable                $1130
	CR Cash                         ($1130)
*Paying Company A for its products*

```

Now to bring it all together, the sum of these small examples can be shown with a rudimentary income statement and balance sheet, to illustrate exactly how this all fits together. Note that these are assuming no outside activity and that this captures all the activity of Company A and B.

```jsx
Company A's Position

**Income Statement:**
Sales Revenue                ($1000)
Cost of Goods Sold            $ 750
								             -------
Net Profit:                  ($ 250)

**Balance Sheet:**
Cash                          $ 565
Sales Tax Receivable          $  65
                             -------
Total Assets:                 $ 630

Wages Payable                ($ 250)
Sales Tax Payable            ($ 130)
                             -------
Total Liabilities:           ($ 380)
Total Equity                 ($ 250)
                             -------
Total Liabilities and Equity ($ 630)

```

```jsx
Company B's Position

**Income Statement:**
Sales Revenue                ($1200)
Cost of Goods Sold            $1000
Wages Expense                 $  75
								             -------
Net Profit:                  ($ 125)

**Balance Sheet:**
Cash                          $ 226
Sales Tax Receivable          $ 130
                             -------
Total Assets:                 $ 356

Wages Payable                ($  75)
Sales Tax Payable            ($ 156)
                             -------
Total Liabilities:           ($ 231)
Total Equity                 ($ 125)
                             -------
Total Liabilities and Equity ($ 356)

```

You'll notice in both examples that total assets equal total liabilities and equity, which is one of the fundamental rules.

**Cost of Goods Sold**

We haven't spoken about `cost of goods sold` (COGS) yet, but I wanted to illustrate this as a particular example of some of the hidden complexity of accounting. COGS represents what you spent in order to earn your revenue. So, Company B bought inventory for $1000 and sold it for $1200. While it received $1200 in cash (plus sales tax), it had already spent $1000 to get there, so we can't take credit for earning all of that money. 

There's a slight difference between COGS between Company A and Company B. You might have noticed that COGS for Company A includes $250 of labour, while Company B did not. This was on purpose and not an oversight. The "cost" of an inventory item that is sold includes everything that is needed to get an item prepared for sale. Company A manufactured the items, so the labour involved in manufacturing them is an essential part of that preparation.

**Net Profit**

After considering the revenue earned, and the money spent on expenses, a company is left with `net profit`. The examples above are a simple illustration of how to think about the concept of net profit. In effect, net profit is the *incremental* value that the company added. 

### Matching

One other thing I wanted to bring up was "matching" transactions between different companies. . They each have their own set of financial records that they track themselves. Would it be possible for *all* companies to keep one single set of financial records? In our example above, Company A sold products to Company B for $1000 plus $130 in sales tax. Our two transactions looked like this:

```jsx
**Company A:**
DR Accounts Receivable            $1130
DR Cost of Goods Sold             $ 750
	CR Sales Revenue               ($1000)
	CR Sales Tax Payable           ($ 130)
	CR Finished Product Inventory  ($ 750)

****Company B:**
**DR Inventory                       $1000
DR Sales Tax Receivable            $ 130
	CR Accounts Payable             ($1130)
```

The amounts recorded as sales revenue and inventory matched each other, as well as the amounts recorded as accounts receivable/accounts payable. 

Another example would be storing cash in a bank account. When you deposit cash, you are creating an asset for yourself (`DR Cash`). At the same time, you're creating a `liability` from the bank. If you give the bank $100, the bank owes you $100 (as an aside, this is why the bank calls deposits `credits`, because they owe you money instead of the other way around. A simple way to think about this is that the debits/credits on your bank account are from the bank's perspective, not from yours. This is also why a card that lets you pay with your bank cash is called a debit card). This transaction would look something like this:

```jsx
Bank Perspective:
DR Cash                            $100
CR Deposit Liability              ($100)

Customer Perspective:
DR Cash                            $100
CR Revenue? Due to shareholdeR?   ($100)
```

Based on those examples, all transactions could in theory probably be matched with all other transactions across countries. A debit from one company is matched with a credit in the other. Unfortunately, reality is not as simple as these examples. There are a number of common cases that cause transactions to appear differently on one side than the other. Two big examples are:

- Accounting estimates.
- Foreign exchange

### Accounting Estimates

Accounting standards require a number of things to be included in financial statements even if the exact number has not been determined yet. The rules on whether or not something should be accrued is beyond this scope, but an example would be the results of a lawsuit. If the company is expecting to need to pay a settlement for a lawsuit, it will be required to record an estimate of how much it expects to spend. This is recorded something like

```jsx
DR Lawsuit expense                $50,000
CR Accrued liabilities           ($50,000)
```

The difference comes in on the opposing side of the lawsuit. Generally, provisions like this will need to be made for expenses, not for revenue, so the other company likely wouldn't be recording anything at all. So, this would be a one sided transaction.

Assuming that the company would be able to record something, it's possible that the opposing party's estimate would be difference. If Company A is expecting to spend $50,000, Company B might only be expecting $30,000.

### Foreign exchange

When transactions occur in different currencies, there will likely be differences in how these are converted. Companies generally record all of their transactions in their home currency, or in the currency that they generally transact in. Transactions in other currencies need to be translated to that home currency. These translations generally occur at an average rate (average over a day or a month). These average rates probably will be different