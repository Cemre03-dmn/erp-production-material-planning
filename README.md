# ERP-Supported Production and Material Planning in Defense Industry

This project models the production and material planning process of a hydraulic actuator (HA-001) in a defense-industry scenario using **Odoo ERP**, with analysis in **Excel** and reporting in **Power BI**.

> **Note:** All company, product, stock, cost and capacity data are fictional. The goal is to demonstrate how an ERP-based planning system can be structured, not to measure the performance of a real company.

## Tools

| Tool | Role |
|------|------|
| Odoo ERP | Products, BOM, inventory, reordering rules, purchasing, work centers |
| Excel | Operation time, capacity, and cost calculations; scenario analysis |
| Power BI | Dashboard for stock levels, capacity usage, and cost indicators |

## Scenario

The main product is **HA-001 Hydraulic Actuator**, made of six components:

| Code | Component | Qty per HA-001 |
|------|-----------|----------------|
| SG-001 | Cylinder Body | 1 |
| PS-001 | Piston | 1 |
| ML-001 | Shaft | 1 |
| KS-001 | Seal Kit | 1 |
| HR-001 | Hydraulic Fitting | 2 |
| BK-001 | Cover | 1 |

## Key Steps

1. **Product cards and BOM:** Each component is defined as a separate product, and the bill of materials is linked to HA-001.
2. **Production order (30 units):** Odoo calculates component consumption from the BOM and updates stock levels.
3. **Min-max policy:** Each component has minimum and maximum stock levels. When stock falls below the minimum, a replenishment need is created.
4. **Purchasing:** Replenishment routes are set to "Buy". Received materials return stock to the maximum level.
5. **Operations:** Production is split into five operations: CNC machining, hydraulic assembly, leak testing, final assembly, and quality control.
6. **Capacity analysis:** Work center capacity is 40 hours per week. At 40 units, CNC usage is 85.5%. At 50 units, it reaches 106.9%, making CNC the main capacity constraint.
7. **Cost analysis:** Material cost for 30 units is 66,000 TL. Work center cost for 30 units is 63,946.86 TL.

## Repository Contents
- `ERP_Production_Material_Planning.docx`: Full project report
- Production_Analysis.xlsx`: Operation time, capacity and cost calculations (Excel)

## Tech Stack

Odoo ERP · Excel · Power BI · Inventory management · BOM · MRP · Capacity planning · Cost analysis

