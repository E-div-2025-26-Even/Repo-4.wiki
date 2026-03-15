# NEED STATEMENT
## Industrial Processing System

---

# 3.1 Question and Answer
## System Requirements – Automatic Powder Mixing and Batching Prototype

| # | Question | Answer | Objective | Function | Constraint |
|---|---|---|---|---|---|
| 1 | What is the main purpose of the system you want us to build? | We want a system that automatically measures and mixes different powders to simulate an industrial powder batching process. | Yes |  |  |
| 2 | How many batches should the machine process in a minute? | Since it is a prototype, preparing at least 2–3 powder batches per minute is sufficient. |  |  | Yes |
| 3 | What type of materials will the machine handle? | Dry powders such as flour, coffee powder, detergent powder, or sand for demonstration. |  |  | Yes |
| 4 | Should the system detect the presence of a container automatically? | Yes, the system should detect the container using sensors before starting the mixing process. |  | Yes |  |
| 5 | How should the powder be transferred to the mixing chamber? | Using gravity flow or a controlled feeder mechanism. | Yes |  |  |
| 6 | Should the system measure powder quantity accurately? | Yes, load cells should measure the powder weight before mixing. | Yes |  |  |
| 7 | Should the machine mix powders automatically? | Yes, a DC motor should rotate mixing blades for automatic powder mixing. | Yes |  |  |
| 8 | What kind of control system should we use? | Use a microcontroller-based system such as Arduino. | Yes |  |  |
| 9 | Should the machine provide visual feedback about its status? | Yes, the LCD display should show weight, mixing status, and completion messages. |  | Yes |  |
| 10 | Should the machine alert the user when mixing is complete? | Yes, a buzzer should indicate the completion of the mixing process. |  | Yes |  |
| 11 | What is the maximum budget for this project? | The project budget should be under ₹4000. |  |  | Yes |
| 12 | How large can the system be? | The system should be compact enough to fit on a tabletop for demonstration. |  |  | Yes |
| 13 | Should the system allow users to select powder ratios? | Yes, a keypad should allow users to select mixing ratios. | Yes |  |  |
| 14 | How should the system behave if no container is detected? | The mixing motor should not start if no container is present. |  | Yes |  |
| 15 | Should the system be safe for students to operate? | Yes, safety is very important. | Yes |  |  |
| 16 | How quickly should the prototype be built? | Within 60–70 days. |  |  | Yes |
| 17 | Should the machine be easy to repair and modify? | Yes, the design should be modular. | Yes |  |  |
| 18 | Should the machine work continuously or only when materials are available? | It should operate only when materials are available and detected by sensors. | Yes |  |  |
| 19 | Should the system show when the mixing process is completed? | Yes, it should indicate completion through display and buzzer. |  | Yes |  |
| 20 | Should the system demonstrate industrial automation concepts? | Yes, the project should mimic real industrial powder batching systems. | Yes |  |  |

---

# 3.2 Basic Survey and Requirements

Automatic powder mixing and batching systems are widely used in industries such as food processing, pharmaceutical manufacturing, chemical production, and construction materials. These systems ensure accurate measurement and uniform mixing of powdered substances.

Automation improves efficiency, reduces manual errors, and maintains consistent product quality.

The prototype system uses an **Arduino microcontroller**, **load cells with HX711 modules**, and a **DC motor-driven mixing mechanism**. Sensors detect container presence while an **LCD display and buzzer** provide system feedback.

---

# 3.3 Identifying Client's Objectives

## Project Objectives

| Sl No | Objective |
|------|-----------|
| 1 | Demonstrate an automated powder mixing and batching system |
| 2 | Provide reasonable throughput for prototype demonstration |
| 3 | Enable automation using sensors and control logic |
| 4 | Ensure accurate measurement of powder quantities |
| 5 | Allow easy monitoring of system status |
| 6 | Enable user selection of mixing ratios using a keypad |
| 7 | Maintain a compact design suitable for tabletop demonstration |
| 8 | Prevent powder spillage during operation |
| 9 | Ensure the system is safe for students to operate |
| 10 | Support maintainability through modular design |
| 11 | Demonstrate real industrial automation concepts |

---

# System Constraints

| Sl No | Constraints |
|------|-------------|
| 1 | Limited processing speed of 2–3 powder batches per minute |
| 2 | Materials limited to dry powders for demonstration |
| 3 | Use of Arduino microcontroller for system control |
| 4 | Maximum project budget of ₹4000 |
| 5 | System must be compact enough to fit on a table |
| 6 | System must follow safety requirements for student operation |
| 7 | Prototype must be built within the project timeline |

---

# System Functions

| Sl No | Functions |
|------|-----------|
| 1 | Measure powder quantities automatically |
| 2 | Mix powders automatically |
| 3 | Detect container presence using sensors |
| 4 | Transfer powder to the mixing chamber |
| 5 | Rotate mixing blades using a DC motor |
| 6 | Monitor weight using load cells |
| 7 | Stop mixing after the required time |
| 8 | Display system status on LCD |
| 9 | Allow ratio selection through keypad |
| 10 | Provide buzzer alert when mixing is completed |
| 11 | Prevent operation if no container is detected |
| 12 | Ensure modular design for easy maintenance |

---

# Problem Definition

Design and develop a semi-automated powder mixing and batching system capable of accurately measuring and mixing powdered materials. The system should assist users in preparing powder mixtures efficiently while maintaining reliability and ease of operation.

The machine must be **compact, portable, and user-friendly**, making it suitable for small-scale processing and educational demonstrations. The total development cost must remain within **₹4000**, encouraging the use of affordable and easily available components.

For quality assurance, the system must incorporate **load cells to measure powder weight accurately** before mixing. The machine should prevent the mixing process if the required powder quantity is not available and notify the user once the mixing process for each batch is completed.