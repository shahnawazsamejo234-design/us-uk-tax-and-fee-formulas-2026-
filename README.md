# US ($) & UK (£) Tax, VAT, and E-Commerce Fee Formulas (2026 Reference)

An open-source mathematical reference repository covering standard 2026 **United States (IRS)** and **United Kingdom (HMRC)** tax formulas, reverse VAT/sales tax equations, payment gateway reverse-fee calculations, and marketplace seller net-margin formulas.

Live interactive web tools implementing these equations are maintained at **[MetricStack](https://metricstackhq.com/)**.

---

## 1. Reverse VAT & US Sales Tax Formulas

When a price already includes VAT (UK) or Sales Tax (US), divide the gross total by `1 + Tax Rate` (where the rate is expressed as a decimal) rather than subtracting a flat percentage.

### Equations
* **Net (Pre-Tax) Price:** `Net Price = Gross Total ÷ (1 + Tax Rate)`
* **Extracted Tax Amount:** `Tax Amount = Gross Total - Net Price`

### Common 2026 Rates
* **UK Standard VAT (20%):** `Net Price = Gross Total ÷ 1.20`
* **UK Reduced VAT (5%):** `Net Price = Gross Total ÷ 1.05`
* **US State + Local Sales Tax (e.g., 8.25%):** `Net Price = Gross Total ÷ 1.0825`

> **Interactive Tool:** [Reverse VAT & Sales Tax Calculator](https://metricstackhq.com/tools/reverse-vat-sales-tax-calculator)

---

## 2. Payment Processing & Reverse Fee Equations (Stripe & PayPal)

To determine how much to invoice a client so that your net payout equals your target amount after percentage (`p`) and fixed (`f`) processing fees:

### Equations
* **Standard Net Payout:** `Net Payout = Gross Charge - (Gross Charge × p + f)`
* **Reverse Charge Amount (To Receive Exact Target):** `Amount to Charge = (Target Net Payout + f) ÷ (1 - p)`

### Benchmark Fee Structures
* **US Domestic Card (2.9% + $0.30):** `Amount to Charge = (Target + 0.30) ÷ 0.971`
* **UK Domestic Card (1.5% + £0.20):** `Amount to Charge = (Target + 0.20) ÷ 0.985`

> **Interactive Tool:** [PayPal & Stripe Fee Calculator (US & UK)](https://metricstackhq.com/tools/paypal-stripe-fee-calculator)

---

## 3. UK Petrol & Road Trip Fuel Cost Formula

In the United Kingdom, fuel is priced in **pence or pounds per litre**, while vehicle efficiency is measured in **Imperial Miles Per Gallon (MPG)**.

### Conversion Constant
* **1 Imperial Gallon:** `4.54609 Litres`

### Equations
* **Gallons Required:** `Gallons = Round-Trip Distance (Miles) ÷ Vehicle MPG`
* **Litres Required:** `Litres = Gallons × 4.54609`
* **Total Trip Fuel Cost (£):** `Total Cost (£) = Litres × Fuel Price per Litre (£)`

> **Interactive Tool:** [UK Petrol & Road Trip Fuel Cost Calculator](https://metricstackhq.com/tools/uk-petrol-and-road-trip-fuel-cost-calculator)

---

## 4. Freelance Hourly Rate & Salary Conversion Formula

Converting an annual target income into a sustainable freelance hourly rate requires accounting for non-billable administrative hours, paid time off (PTO), overhead expenses, and self-employment taxes.

### Equation
* **Minimum Billable Hourly Rate:** `(Target Net Income + Annual Overhead + Estimated Tax Reserve) ÷ (Billable Weeks/Year × Billable Hours/Week)`

> **Interactive Tool:** [Salary to Hourly & After-Tax Rate Calculator](https://metricstackhq.com/tools/salary-to-hourly-after-tax-calculator)

---

## 5. E-Commerce Break-Even ROAS & Marketplace Fees

### Break-Even Return on Ad Spend (BEROAS)
* **Profit Margin (%):** `(Selling Price - COGS - Shipping - Platform Fees) ÷ Selling Price`
* **Break-Even ROAS:** `1 ÷ Profit Margin (as decimal)`

> **Interactive Tools:**
> * [Break-Even ROAS Calculator (BEROAS)](https://metricstackhq.com/tools/break-even-roas-calculator)
> * [eBay, Etsy, Depop & Poshmark Seller Fee Calculator](https://metricstackhq.com/tools/ebay-etsy-depop-poshmark-fee-calculator)
> * [Appliance Running Cost Calculator (US $ & UK £)](https://metricstackhq.com/tools/appliance-running-cost-calculator)

---

## License & Attribution
Formulas documented under **MIT License** for educational and developer reference. Maintained by [MetricStack](https://metricstackhq.com/).
