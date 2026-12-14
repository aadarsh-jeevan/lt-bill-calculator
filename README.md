# What crossing 20 kW really costs

**An LT industry bill and penalty calculator.** It is for small industrial units on a low-tension (LT) connection in Maharashtra: powerloom sheds, workshops and small factories.

**Live page:** https://aadarsh-jeevan.github.io/lt-bill-calculator/

![Overview](images/overview.png)

## The problem

Up to 20 kW, an LT industrial bill is simple: a flat fee per connection plus a rate per kWh. When the unit's maximum demand crosses 20 kW, the first months look harmless, because the penalty on 1 kW over is small. In some DISCOM areas, though, a few months over the line move the connection automatically, and permanently, to the **"above 20 kW"** category. That category brings:

- a **demand charge on every kVA** of maximum demand, not a flat fee;
- a **higher energy rate**;
- **billing in kVAh**, so a poor power factor is now paid for;
- a **bigger security deposit**.

Half a kW can decide which bill a unit pays for years. This calculator puts rupees on that.

## Reference result

The default case is 4,370 kWh a month (a bill of about ₹35,000), a maximum demand of 21 kW and a power factor of 0.90, at FY 2026-27 rates.

| | Monthly bill |
|---|---|
| Up to 20 kW (today) | ₹34,998 |
| A month over the line (assumed penalty) | ₹35,932 |
| After the change, every month | **₹54,423** (+₹19,424, +56%) |
| Extra over 24 months, with an assumed ₹50,000 deposit | **≈ ₹4.7 lakh** |

Holding the power factor at 0.99 with an APFC panel lowers the extra cost but does not remove it.

![Results](images/results.png)

## What you can change

- **Tariff year:** FY 2025-26 to FY 2029-30, as set in the order.
- **Your bill:** units a month, or type last month's bill amount and let the calculator work out the units.
- **Demand and power factor:** the meter's maximum demand and the average power factor.
- **Utility rules:** the penalty per kVA, the months over the line before the change, and the extra deposit.
- **Charges from your bill:** fuel adjustment charge and electricity duty.

## Sources and assumptions

- **Rates:** LT V Industry and HT I(A) Industry, energy charge plus wheeling charge, from the summary tariff tables (Annexure II) of the **MERC order in Case No. 75 of 2025, dated 25 March 2026**. Above 20 kW, energy is billed per kVAh from 1 April 2025, per the order.
- **Penalty, deposit and the automatic change are assumptions.** The order does not set them. The automatic, permanent change is a rule reported from the field in a Maharashtra DISCOM area. Check your own supply conditions and replace the defaults.
- **Demand charge:** billed on the recorded maximum demand in kVA. Any minimum billing demand is not modelled.
- **Fuel adjustment charge and duty:** zero by default; copy them from your bill.
- **One-time conversion charges:** not modelled yet. They will be added when the conditions are confirmed.

This is a teaching tool, not a billing engine. It is not any real unit's bill.

## How it works

It is a single HTML file with no build step and no data leaving the browser. Open `index.html` locally or use the live page.

## Related

- [Demand Controller Twin](https://github.com/aadarsh-jeevan/demand-controller-twin): a month of 15-minute meter slots in a loom shed, and whether a controller that trips looms to hold 20 kW is worth it.
- [DG Backup Twin](https://github.com/aadarsh-jeevan/dg-backup-twin): the cost of running a diesel generator underloaded and poorly maintained.

## About

Built by Aadarsh from his field experience in energy audits, with AI assistance (Claude).

Licence: [CC BY-NC-SA 4.0](LICENSE).
