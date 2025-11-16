# Week 5 - OpenROAD Flow Setup and Floorplan + Placement

## 🚗 vs. 👨‍✈️ OpenROAD vs. OpenROAD-flow-scripts

Before the installation, it's crucial to understand the difference between the **OpenROAD application** (the "engine") and **OpenROAD-flow-scripts** (the "driver").

  * **🚗 OpenROAD (The Engine):** This is the core C++ application. It's a single, powerful tool with a Tcl interface that can perform specific physical design tasks (like placement, routing, etc.).

  * **👨‍✈️ OpenROAD-flow-scripts (The Driver):** This is a set of **automation scripts** (Makefiles, Tcl, and Python) that *uses* the OpenROAD engine. It manages the entire RTL-to-GDSII flow, automatically calling OpenROAD (and other tools like Yosys for synthesis) in the correct sequence.

**For running a full design, we always want to use `OpenROAD-flow-scripts`.**

### Key Differences at a Glance

| Feature | 🚗 OpenROAD (The Application) | 👨‍✈️ OpenROAD-flow-scripts (The Automation) |
| :--- | :--- | :--- |
| **What it is** | A single, powerful C++ executable | A collection of Makefiles & Tcl scripts |
| **Primary Use** | Performing one specific PD task at a time (e.g., `global_placement`) | Running the *entire* automated RTL-to-GDSII flow |
| **How to use it** | In a Tcl shell or GUI, running manual commands | From the terminal, running a single `make` command |
| **Installation** | Complex, manual compilation from source | Simple `git clone` & running a setup script |

-----

## ⚙️ Installation of OpenROAD-flow-scripts

This guide details the process of building all the flow's tools (including OpenROAD and Yosys) from their original C++ source code. This method gives the latest features but takes significantly longer.

### 1\. Clone the Repository and Submodules

```bash
git clone --recursive https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts.git
cd OpenROAD-flow-scripts
```


  * **What this does (step-by-step):**
      * `git clone`: Downloads the main `OpenROAD-flow-scripts` repository, which contains all the automation scripts (Makefiles, Tcl, etc.).
      * `--recursive`: This is a **critical** flag. It tells Git to also download the source code of all the "submodules" nested inside, which includes the entire source for `tools/OpenROAD`, `tools/yosys`, and other required tools. 

### 2\. Run the Full Dependency Installer

```bash
sudo ./etc/DependencyInstaller.sh -all
```


  * **What this does:**
      * `sudo`: Runs the script with "superuser" (administrator) privileges, which are required to install software system-wide.
      * `./etc/DependencyInstaller.sh`: This is the main setup script which is running.
      * `-all`: This flag tells the script to do *everything*. This includes:
        1.  **Installing system packages:** It runs `apt update` and installs all required development libraries (like `build-essential`, `cmake`, `python3-dev`, `libboost`, etc.).
        2.  **Triggering Local Builds:** Instead of downloading pre-built binaries, this flag tells the script to build every tool from scratch.

### 3\. Build Process

```bash
./build_openroad.sh --local 
```
* **NOTE: This takes a lot of time took me 4 hrs so be patient **

 * **What this does:**
      * `./build_openroad.sh`: This is the dedicated shell script inside the `tools/OpenROAD` folder responsible *only* for compiling the OpenROAD C++ source code.
      * `--local`: This flag tells the script to install the final `openroad` executable into the local `tools/install/` directory within the `OpenROAD-flow-scripts` folder, rather than trying to install it system-wide (which would require `sudo`). This is exactly what the flow needs.

### 4\. Verify the installation 

```bash
source ./env.sh
openroad -help
yosys -help
```

<img width="1920" height="923" alt="w5-1" src="https://github.com/user-attachments/assets/afb816d4-f372-4169-9752-6df88ec75118" />


<img width="1920" height="923" alt="w5-2" src="https://github.com/user-attachments/assets/cd7eb351-d865-4392-bf41-b3fa6c28e18b" />


-----

## 🗺️ Example Flow: Floorplan + Placement for 'gcd' using 'nanogate45'

```bash
cd OpenROAD-flow-scripts
cd flow
make place
```
### 1. Synthesis (Stage 1)

* **Command Triggered:** `1_yosys_synthesis`
* **What it Did:** This stage uses **Yosys** to synthesize the design.
    * It reads the Verilog source code (`designs/src/gcd/gcd.v`).
    * It reads the "liberty" file (`.lib`) for the `nanogate45` PDK, which describes all the available standard cells (like `AND`, `OR`, `DFF`, etc.).
    * It converts an abstract Verilog code into a **netlist**—a specific list of those standard cells and how they are connected.


### 2. Floorplan (Stage 2)

* **Command Triggered:** `2_1_floorplan`, `2_3_floorplan_tapcell`, `2_4_floorplan_pdn`
* **What it Did:** Immediately after synthesis, the floorplan stage began.
    * `2_1_floorplan`: This command initialized the chip's boundaries (the **die**) and the area for placing cells (the **core**). The log shows it achieved a `56% utilization`. It also created the horizontal standard cell rows.
    * `2_3_floorplan_tapcell`: This inserted **tap cells** (`TAP-0004] Inserted 48 endcaps.`). These are special cells placed in the rows to provide a good connection to the power and ground grid, preventing a "latch-up" condition.
    * `2_4_floorplan_pdn`: This generated the **Power Distribution Network** (`[INFO PDN-0001] Inserting grid:`). This is the metal grid (VDD and GND) that delivers power to all the cells.



### 3. Placement (Stage 3)

* **Command Triggered:** `3_1_place_gp_skip_io`, `3_5_place_dp`
* **What it Did:** With the floorplan and power grid ready, the flow began placing the 551 standard cells from the synthesized design.
    * `3_1_place_gp...`: This is **Global Placement**. The tool finds the *optimal approximate* location for all cells to minimize wire length and congestion. At this stage, cells are allowed to overlap.
    * `3_5_place_dp...`: This is **Detailed Placement**. The tool takes the "illegal" global placement and legalizes it. It snaps all cells to the grid, ensures there are **zero overlaps** (`[INFO DPL-0312] Found 0 overlaps...`), and fine-tunes the locations to meet design rules.



---

## 🔬 Results: Floorplan, Placement, and Timing

```bash
make gui_final
```
NOTE: You may get in different color that is absolutely fine cause i changed my color settings that's it.
### 1. Floorplan Visualization

<img width="1920" height="923" alt="w5-3" src="https://github.com/user-attachments/assets/45a73bbd-68fd-4a3f-bac3-eed382b21ae2" />

This screenshot shows the successful output of the **floorplanning stage** loaded in the OpenROAD GUI.

* **Die and Core:** It displays the initialized die boundary (outer rectangle) and the core area (inner rectangle) where cells will be placed.
* **Standard Cell Rows:** The horizontal blue lines are the empty standard cell rows, which are essential for placement of the Standard cells.
* **Power Grid (PDN):** The overlaid grid of thick pink and green lines is the Power Distribution Network, which delivers VDD (power) and GND (ground) across the chip.

### 2. Detailed Placement Visualization

<img width="1920" height="923" alt="w5-4" src="https://github.com/user-attachments/assets/4cda7b38-1427-4c49-8ade-af04e84c8e10" />

conjestion analysis

### 3. Post-Placement Static Timing Analysis (STA) Report

<img width="1127" height="592" alt="Screenshot 2025-11-16 104842" src="https://github.com/user-attachments/assets/bce0694c-0214-4acc-bfae-cdb4c1271ddd" />


This screenshot shows the text report (`3_detailed_place.rpt`) generated after placement. This report analyzes if the design is fast enough to meet its clock speed.

* **Critical Path:** The report details the single worst-offending path in the design.
* **Timing Violation:** The most important line is at the bottom: **`slack (VIOLATED) -0.01`**.
* **Conclusion:** This indicates the design is **failing timing** by a very small margin (0.01ns). The "data arrival time" (0.37ns) is just slightly later than the "data required time" (0.37ns). This is a common result after placement, and this violation can be fixed in the upcoming Clock Tree Synthesis (CTS) and routing stages.
