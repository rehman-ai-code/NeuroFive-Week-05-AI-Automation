# Week 5 — Test Cases

The AI customer feedback automation was tested with three different feedback scenarios.

## Test Case 1 — Positive Feedback

**Input:**

> The website is excellent and very easy to use.

**Expected Result:**
- Sentiment: Positive
- Priority: Low or Medium
- AI generates a relevant category and summary.

**Result:** Passed

---

## Test Case 2 — Negative Feedback

**Input:**

> The checkout keeps failing and I cannot complete my payment.

**Expected Result:**
- Sentiment: Negative
- Priority: High
- AI identifies the checkout/payment issue.

**Result:** Passed

---

## Test Case 3 — Neutral Feedback

**Input:**

> I have a question about the available subscription plans.

**Expected Result:**
- Sentiment: Neutral
- Priority: Low or Medium
- AI generates a relevant category and summary.

**Result:** Passed

---

## Overall Testing Result

All three test cases were successfully processed through the complete automation workflow.

Google Forms → Google Sheets → Make → Google Gemini AI → Google Sheets

The generated Category, Sentiment, Priority, and Summary values were successfully added to the final Google Sheet.