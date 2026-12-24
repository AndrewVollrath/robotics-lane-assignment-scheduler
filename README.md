# Robot Palletizing Lane Assigner

An interactive web-based scheduling and resource allocation tool designed to assign active production line SKUs to robotic palletizing lanes based on priority rankings, equipment availability, and real-time floor constraints.

## Operational Problem Solved
Manually routing multiple production lines to shared robotic palletizing lanes creates bottlenecks, routing conflicts, and downtime when a lane goes out of service. This tool automates lane assignments while maintaining full operator visibility and override control.

## Key Features
* **Priority-Based Lane Allocation:** Matches active production line SKUs against ranked lane preferences (`R1-2`, `R1-3`, `R2-2`, `R2-3`, `R3-2`, `R3-3`).
* **Maintenance & Fault Handling (Broken Lanes):** Allows operators to flag out-of-service lanes so the algorithm automatically excludes them and reroutes volume.
* **Manual Override Controls:** Supports pinning specific production lines to designated lanes when special runs or testing require manual routing.
* **Auditability & Diagnostics:** Includes a live **Algorithm Decision Log** explaining why each assignment was made, alongside a **Conflict Log** and **Floor View** for shift handoffs.
* **SKU Catalog Management:** Built-in product database allowing engineers to add, browse, and update lane rankings for new SKUs.

## Technologies Used
* HTML5, CSS3 (Dark Mode UI), Vanilla JavaScript
