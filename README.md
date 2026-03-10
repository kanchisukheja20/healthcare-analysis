# Healthcare Analysis

A business report analyzing patient data through Excel-based dashboards and visualizations. This project compiles insights about patient demographics, prescriptions, charges, and diagnoses to support healthcare decision-making.

## Table of Contents

1. [Introduction](#introduction)
2. [Dataset / Inputs](#dataset--inputs)
3. [Tech Stack](#tech-stack)
4. [Installation](#installation)
5. [Usage](#usage)
6. [Analysis & Business Questions](#analysis--business-questions)
7. [Results & Insights](#results--insights)
8. [Project Structure](#project-structure)
9. [Contributing](#contributing)
10. [License](#license)
11. [Contact](#contact)

## Introduction

This repository contains a healthcare analysis report created using Microsoft Excel. It includes dashboards and charts summarizing information about patients, such as gender distribution, blood types, prescription counts, charges, and diagnosis codes. The goal is to provide an accessible overview for stakeholders interested in patient trends and resource utilization.

## Dataset / Inputs

The analysis is based on a set of structured patient records containing fields like:

- `PatientID`
- `Gender` (Male, Female, Non-Binary)
- `BloodType` (A+, A-, B+, etc.)
- `PrescriptionID` and `MedicationID`
- `ChargeAmount`
- `DiagnosisID` / `ICD10_Code`
- `PharmacyID` / `CPT_Code`

Data is provided in spreadsheet form (Excel). No external database or APIs are required.

## Tech Stack

- Microsoft Excel (primary tool for data manipulation and dashboard creation)
- Git (version control)
- Markdown (documentation)

> _Note: This project is predominantly an Excel workbook; additional scripting or software is not included._

## Installation

No installation is required to view the analysis. To reproduce or modify the report:

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/healthcare-analysis.git
   ```
2. Open the Excel file(s) located in the repository using Microsoft Excel or a compatible spreadsheet application.

## Usage

- Navigate through the Excel workbook tabs to explore different charts and summaries.
- Use the provided slicers/filters (e.g., by `BloodType`, `Gender`, `PharmacyID`) to interactively adjust the displayed data.
- Update or extend the data by editing the source tables within the workbook.

## Analysis & Business Questions

The report addresses several business questions such as:

- What is the gender distribution of the patient population?
- How many patients fall into each blood type category?
- Which pharmacies or medications are most frequently prescribed?
- What are the total charges by procedure or diagnosis code?

These questions are visualized via bar charts, pie/doughnut charts, and line graphs.

## Results & Insights

Key findings from the current dataset include:

- **Total Patients:** 300 (111 female, 95 male, remainder non-binary)
- **Prescription counts** vary across four main medication IDs (MED01–MED04).
- **Charge distribution** is shown in a doughnut chart by CPT code, indicating relative proportions.
- **Diagnosis trends** over sample codes such as E11.9, I10, J06.9, etc.

> _Replace or expand this section with actual insights once the data is analyzed further._

## Project Structure

```
/LICENSE
/README.md          # Project documentation
/dashboard/         # Dashboard files (Excel workbooks)
/excel_report/      # Raw or processed reports
```

The primary content is within the `dashboard` and `excel_report` directories containing Excel files and any exported images.

## Contributing

Contributions are welcome! If you have additional data, improvements to the analysis, or enhanced visualizations, please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/my-improvement`).
3. Commit your changes and push the branch.
4. Open a pull request detailing your enhancements.

Please ensure that any sensitive patient information is anonymized before sharing.

## License

This project is licensed under the [MIT License](LICENSE). See the `LICENSE` file for details.

## Contact

For questions or further information, please contact the project owner at `kanchisukheja20@gmail.com` or open an issue in this repository.


