# Creator CPM Calculator

**What should you pay a creator?** Price creator and UGC deals the way you'd price ads: by CPM,
the cost of 1,000 views.

**[Open the calculator →](https://sssrain.github.io/creator-calculator/)**

1. **Fair price**: paste a creator's last 10 view counts. It takes the **median**, so one viral video
   doesn't inflate the price, multiplies by your target CPM, and tells you whether their quote is
   a deal, a counter, or a walk-away.
2. **Gifting**: "free" product posts aren't free. Product + shipping + fee, divided by views,
   and adjusted for creators who never post.
3. **Campaign**: log each creator's cost and views, see each one's CPM against your paid social CPM,
   and find who to rebook.

## The maths

```
CPM        = cost ÷ views × 1,000
Fair price = median views ÷ 1,000 × target CPM
```

Example: a creator's last 10 videos got 3,700 to 5,200 views, plus one 61,000 hit.
Median 4,500, average about 10,000. At a £15 target CPM the fair price is about **£68**, not the
£150 the average would suggest.

I use this logic to price creator deals at a DTC skincare brand and for my own app's UGC.

## Run it

It's one HTML file with no dependencies. Open `index.html` in a browser, or use the hosted version.
Nothing is sent anywhere; the campaign table is saved only in your browser.

---

Built by [Sofya Sinkina](https://www.linkedin.com/in/sofya-sinkina). MIT licence.
