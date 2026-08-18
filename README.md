# Adik John - Malaysian Recon Car Advisor

An academic knowledge-representation project developed for an assignment at APU. **Adik John** is a rule-based advisor designed to help users explore Malaysian recon cars and understand the main stages of buying one.

The project represents domain knowledge using **frames** for vehicle data and **production rules** for recommendations, financing, insurance, road tax, and the buying journey. This repository contains the knowledge base and agent instructions; it does not include an executable chatbot interface or inference engine.

## Project objectives

- Represent recon-car listings in a structured, reusable frame format.
- Recommend suitable cars based on a buyer's budget and intended use.
- Guide a buyer from vehicle selection through payment and collection.
- Estimate hire-purchase loan repayments from user-supplied inputs.
- Estimate motor-insurance premiums and Malaysian road tax using production rules.
- Keep the advisor's responses within a defined knowledge boundary.

## Knowledge-base coverage

The included dataset contains 21 vehicle instances across four model groups:

- Toyota Alphard 40
- Toyota Alphard 30
- Toyota Land Cruiser LC300
- Toyota GR Yaris

Each vehicle frame may include its model, year, variant, registration status, body type, engine capacity, powertrain, drivetrain, transmission, seats, colours, mileage, price, dealer, features, and image references.

The production rules cover:

- buyer-preference gathering and car recommendations;
- viewing, test-drive, availability, and dealer-contact guidance;
- cash and loan purchase flows;
- flat-rate loan estimates for Maybank, CIMB, and Bank Islam scenarios;
- comprehensive and third-party insurance estimates;
- road-tax calculations for Peninsular Malaysia, Sabah, Sarawak, Labuan, Langkawi, and Pangkor; and
- the steps leading to insurance, JPJ registration, road tax, and vehicle collection.

## Knowledge representation

### Frames

The vehicle inventory uses a hierarchy of model-group frames and individual vehicle frames. Shared properties are stored as defaults at the model-group level, while each vehicle instance provides its own facts.

```text
Frame: A40-01 instance-of: ALPHARD 40
Model: Toyota Alphard
Body Type: MPV
Engine CC: 2500
Transmission: E-CVT
Seats: 7
```

### Production rules

Decision logic is expressed as readable `IF ... THEN ...` rules. For example:

```text
IF [SelectedCarFrame is known]
THEN use [EngineCC] and [RoadTaxCategory]
from the selected car frame.
```

This separation lets the vehicle facts change independently from the reasoning rules.

## Repository structure

```text
.
├── Information Collected/
│   └── Garis-Panduan-Pengiraan-LKM-Bajet-20092.pdf
├── Knowledge Representation/
│   ├── Buying Flow Guidance - Production Rule.txt
│   ├── Car Data - Frame.txt
│   ├── Insurance - Production Rule.txt
│   ├── Instruction.TXT
│   ├── Loan - Production Rule.txt
│   └── Road Tax - Production Rule.txt
└── README.md
```

| File | Purpose |
| --- | --- |
| `Instruction.TXT` | Defines the agent's identity, boundaries, and conversation behaviour. |
| `Car Data - Frame.txt` | Stores model-group and individual vehicle frames. |
| `Buying Flow Guidance - Production Rule.txt` | Controls the end-to-end buying conversation. |
| `Loan - Production Rule.txt` | Validates loan inputs and calculates example repayments. |
| `Insurance - Production Rule.txt` | Contains comprehensive and third-party premium rules. |
| `Road Tax - Production Rule.txt` | Calculates road tax by engine capacity, vehicle category, region, and buyer type. |
| `Garis-Panduan-Pengiraan-LKM-Bajet-20092.pdf` | Reference document for Malaysian motor-vehicle licence (LKM) rates after Budget 2009. |

## How to explore the project

No installation or build step is required because the repository contains a text-based knowledge base.

1. Begin with [`Instruction.TXT`](Knowledge%20Representation/Instruction.TXT) to understand the agent's operating rules.
2. Review [`Car Data - Frame.txt`](Knowledge%20Representation/Car%20Data%20-%20Frame.txt) to see how vehicle knowledge is represented.
3. Follow the buying-flow rules, then inspect the loan, insurance, and road-tax rule sets.
4. To turn the project into a working application, connect these files to a rule engine or chatbot that can retrieve facts, evaluate matching rules, retain conversation state, and format the result for the user.

## Example reasoning flow

```text
User preference
    -> match suitable vehicle frames
    -> select a vehicle
    -> choose cash or loan
    -> arrange insurance
    -> complete JPJ registration
    -> calculate road tax
    -> collect the vehicle
```

For a loan query, the advisor waits until the car price, down-payment percentage, bank, and tenure are all known. For a road-tax query, it reuses the selected vehicle's engine capacity and road-tax category, then requests only the remaining information required by the applicable rule.

## Data and limitations

- Vehicle data was last updated on **3 June 2026** and may become outdated.
- Prices, availability, interest rates, premiums, fees, and regulations must be confirmed with the relevant dealer, bank, insurer, JPJ, or other authority.
- Loan and insurance results are simplified educational estimates, not financial advice or quotations.
- Vehicle images, auction reports, dealer information, and the included government reference document belong to their respective owners.
- External image URLs may expire or change.
- The knowledge base is intentionally limited and does not search the web or call external APIs.

## Academic integrity

This repository is shared as an educational portfolio project. You may study its approach, but do not submit the work as your own or use it in a way that violates your institution's academic-integrity rules.

## Possible future improvements

- Add an executable inference engine and web-based chat interface.
- Store vehicle data in JSON or a database for easier validation and updates.
- Add automated tests for rule boundaries and sample calculations.
- Add citations for every financial and regulatory rule.
- Expand the inventory and support configurable bank and insurance rates.

## Disclaimer

This project is for educational demonstration only. It is not affiliated with APU, JPJ, any vehicle manufacturer, dealer, bank, or insurer.
