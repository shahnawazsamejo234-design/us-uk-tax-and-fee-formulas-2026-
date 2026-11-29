# US ($) & UK (£) Tax, VAT, and E-Commerce Fee Formulas (2026 Reference)

An open-source mathematical reference repository covering standard 2026 **United States (IRS)** and **United Kingdom (HMRC)** tax formulas, reverse VAT/sales tax equations, payment gateway reverse-fee calculations, and marketplace seller net-margin formulas.

Live interactive web tools implementing these equations are maintained at **[MetricStack](https://metricstackhq.com/)**.

---

## 1. Reverse VAT & US Sales Tax Formulas

When a price already includes VAT (UK) or Sales Tax (US), divide the gross total by $1 + r$ (where $r$ is the decimal tax rate) rather than subtracting a flat percentage.

### Equations
* **Net (Pre-Tax) Price:**
  $$\text{Net Price} = \frac{\text{Gross Total}}{1 + \text{Tax Rate}}$$
* **Extracted Tax Amount:**
  $$\text{Tax Amount} = \text{Gross Total} - \text{Net Price}$$

### Common 2026 Rates
* **UK Standard VAT (20%):** $\text{Net Price} = \frac{\text{Gross Total}}{1.20}$
* **UK Reduced VAT (5%):** $\text{Net Price} = \frac{\text{Gross Total}}{1.05}$
* **US State + Local Sales Tax (e.g., 8.25%):** $\text{Net Price} = \frac{\text{Gross Total}}{1.0825}$

> **Interactive Tool:** [Reverse VAT & Sales Tax Calculator](https://metricstackhq.com/tools/reverse-vat-sales-tax-calculator)

---

## 2. Payment Processing & Reverse Fee Equations (Stripe & PayPal)

To determine how much to invoice a client so that your net payout equals your target amount after percentage ($p$) and fixed ($f$) processing fees:

### Equations
* **Standard Net Payout:**
  $$\text{Net Payout} = \text{Gross Charge} - (\text{Gross Charge} \times p + f)$$
* **Reverse Charge Amount (To Receive Exact Target):**
  $$\text{Amount to Charge} = \frac{\text{Target Net Payout} + f}{1 - p}$$

### Benchmark Fee Structures
* **US Domestic Card (2.9% + $0.30):** $\text{Charge} = \frac{\text{Target} + 0.30}{0.971}$
* **UK Domestic Card (1.5% + £0.20):** $\text{Charge} = \frac{\text{Target} + 0.20}{0.985}$

> **Interactive Tool:** [PayPal & Stripe Fee Calculator (US & UK)](https://metricstackhq.com/tools/paypal-stripe-fee-calculator)

---

## 3. UK Petrol & Road Trip Fuel Cost Formula

In the United Kingdom, fuel is priced in **pence or pounds per litre**, while vehicle efficiency is measured in **Imperial Miles Per Gallon (MPG)**.

### Conversion Constant
* $1\text{ Imperial Gallon} = 4.54609\text{ Litres}$

### Equations
* **Gallons Required:**
  $$\text{Gallons} = \frac{\text{Round-Trip Distance (Miles)}}{\text{Vehicle MPG}}$$
* **Litres Required:**
  $$\text{Litres} = \text{Gallons} \times 4.54609$$
* **Total Trip Fuel Cost (£):**
  $$\text{Total Cost (£)} = \text{Litres} \times \text{Fuel Price per Litre (£)}$$

> **Interactive Tool:** [UK Petrol & Road Trip Fuel Cost Calculator](https://metricstackhq.com/tools/uk-petrol-and-road-trip-fuel-cost-calculator)

---

## 4. Freelance Hourly Rate & Salary Conversion Formula

Converting an annual target income into a sustainable freelance hourly rate requires accounting for non-billable administrative hours, paid time off (PTO), overhead expenses, and self-employment taxes.

### Equation
$$\text{Minimum Billable Hourly Rate} = \frac{\text{Target Net Income} + \text{Annual Overhead} + \text{Estimated Tax Reserve}}{\text{Billable Weeks/Year} \times \text{Billable Hours/Week}}$$

> **Interactive Tool:** [Salary to Hourly & After-Tax Rate Calculator](https://metricstackhq.com/tools/salary-to-hourly-after-tax-calculator)

---

## 5. E-Commerce Break-Even ROAS & Marketplace Fees

### Break-Even Return on Ad Spend (BEROAS)
$$\text{Profit Margin (\%)} = \frac{\text{Selling Price} - \text{COGS} - \text{Shipping} - \text{Platform Fees}}{\text{Selling Price}}$$

$$\text{Break-Even ROAS} = \frac{1}{\text{Profit Margin (as decimal)}}$$

> **Interactive Tools:**
> * [Break-Even ROAS Calculator (BEROAS)](https://metricstackhq.com/tools/break-even-roas-calculator)
> * [eBay, Etsy, Depop & Poshmark Seller Fee Calculator](https://metricstackhq.com/tools/ebay-etsy-depop-poshmark-fee-calculator)
> * [Appliance Running Cost Calculator (US $ & UK £)](https://metricstackhq.com/tools/appliance-running-cost-calculator)

---

## License & Attribution
Formulas documented under **MIT License** for educational and developer reference. Maintained by [MetricStack](https://metricstackhq.com/).
