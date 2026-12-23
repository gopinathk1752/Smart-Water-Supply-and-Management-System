# Smart Water Supply and Management System

## 1. Project Abstract

The Smart Water Supply and Management System is an engineering project designed to improve the distribution and management of water in urban environments. The system addresses water level monitoring, water purity assessment, pipeline flow measurement, leakage detection, rainwater harvesting, and wastewater recycling.

Water level indicators use LEDs to identify low, medium, and high tank levels and help prevent unnecessary pump operation and overflow. A TDS meter measures the concentration of dissolved solids in the water, while Hall-effect water flow sensors and an Arduino UNO monitor water movement through pipelines. A graphical indication and LCD display identify leakage, shortage, overflow, or normal flow conditions.

The project also incorporates rooftop rainwater harvesting and an eight-chamber recycling tank for reusing wastewater from kitchen and washing activities. The proposed system supports sustainable water distribution and is applicable to smart cities, towns, villages, residential areas, and other locations requiring intelligent water management.

## 2. Project Overview

The project presents an integrated approach to water monitoring, conservation, supply management, and reuse. It combines sensor-based monitoring with physical infrastructure, including water tanks, distribution pipes, rainwater collection equipment, and a multichamber recycling system.

The system is intended to regulate:

- Water level in storage tanks
- Water pressure and flow in distribution pipelines
- Water quality using TDS measurements
- Water leakage and shortages
- Rainwater collection and storage
- Recycling of wastewater for non-potable applications

The document describes the project as a practical and cost-effective framework for meeting urban water requirements while reducing water loss and preventing water overflow.

## 3. Problem Statement

Water is essential for agriculture, electricity generation, manufacturing, and human health, yet access to clean drinking water remains limited in many parts of the world. Transmission pipelines can lose a significant portion of transported water through leakage, metering problems, public use, theft, and inadequate maintenance.

Additional challenges addressed by the project include:

- Inefficient monitoring of water levels
- Water overflow and unnecessary pump operation
- Contamination and uncertainty regarding water purity
- Illegal or excessive water extraction
- Leakage and shortages within pipelines
- Waste of rainwater
- Discharge of reusable wastewater into the environment

The system seeks to address these issues by monitoring water-related parameters, identifying abnormal pipeline conditions, collecting rainwater, and recycling wastewater.

## 4. Project Objectives

- Improve the control and efficiency of urban water supply systems.
- Determine low, medium, and high water levels in storage tanks.
- Prevent tank overflow and reduce unnecessary pump operation.
- Measure TDS levels to assess whether water is suitable for use.
- Monitor water flow between the source and its destination.
- Identify illegal extraction and pipeline water shortages.
- Detect leakage within distribution pipes.
- Establish rooftop rainwater harvesting for additional water storage.
- Recycle wastewater from kitchens and washing activities.
- Reuse recycled water for gardening, irrigation, and vehicle washing.
- Support sustainable water management in smart cities, towns, villages, and other residential locations.

## 5. Hardware and Software Requirements

### Hardware

The project document identifies the following components:

- Water storage tanks
- LED indicators
- Battery
- Electrical wires
- Breadboard
- Jumper wires
- Arduino UNO
- Hall-effect water flow sensor, YFS401
- Two YFS401 water flow sensors for leakage detection
- LCD display
- LED display
- TDS meter
- Water distribution pipes
- PVC pipes
- Rooftop rainwater collection pipes
- Rainwater collection tank
- Eight-chamber recycling tank
- Sand filter
- Plants, including vetiver in the proposed design
- Recharge well
- Overflow pipe
- Fish, for pest control in the recycled water
- Street and household lighting where included in the physical model

### Software

- The report refers to Arduino programming for processing sensor pulse data and displaying calculated water volume.
- It mentions the use of Tinker Cad for attempting circuit simulation.
- The report does not specify an Arduino IDE, operating system, Arduino library, or software version.

## 6. Technologies and Components Used

| Area | Technology or Component |
|---|---|
| Water level indication | LEDs, battery, wired level detection |
| Water purity measurement | TDS meter |
| Flow measurement | Hall-effect YFS401 water flow sensor |
| Processing unit | Arduino UNO |
| Water leakage detection | Two YFS401 sensors, LED/LCD indication |
| Signal and prototype connections | Breadboard and jumper wires |
| Rainwater harvesting | Rooftop catchment, collection pipes, and storage tank |
| Wastewater recycling | Eight-chamber recycling tank |
| Mechanical separation | Solid-waste removal and oil/grease separation |
| Water treatment | Sedimentation, oxygen supply, organic biological activity, sand filtration |
| Plant-based filtration | Vetiver plant concept or regular plants used in the model |
| Groundwater recharge | Recharge well connected to the overflow pipe |

## 7. Working Principle

### Water Level Indication

The tank level is divided into low, medium, and high ranges. Wires placed at different levels transmit the measured level to LEDs, allowing users to see the amount of water present in the tank.

- The low LED indicates approximately 25% tank capacity.
- The medium LED indicates an intermediate level.
- The high LED indicates a level between approximately 75% and 100%.

### TDS-Based Water Purity Measurement

A TDS meter measures electrical conductivity, from which the total concentration of dissolved solids is estimated. The measured value is expressed in milligrams per litre. In the project, TDS values below 500 mg/L are described as suitable for transfer to the next stage.

### Water Flow and Destination Monitoring

A Hall-effect YFS401 sensor measures pulses generated by water flow through the pipeline. The collected high or low pulse data is transmitted to the Arduino UNO, converted into time and frequency values, and used to calculate water volume. The calculated volume can be displayed on an LCD.

### Leakage Detection

Two YFS401 flow sensors measure water movement at different points in a pipeline. The system compares the estimated and actual travel time for water to pass between the sensors:

- Greater calculated time indicates more water flow through the pipe.
- Equal values indicate normal flow.
- A lower calculated time indicates possible overflow.
- A calculated time of zero indicates no water flow.

The resulting graph and display provide an indication of leakage or normal pipeline conditions.

### Rainwater Harvesting

Rain falling on a building or house roof is collected through rooftop pipes and transferred to a storage tank. The overflow arrangement allows excess water to enter a recharge well and return to the soil.

### Wastewater Recycling

The recycling tank contains eight chambers:

1. Kitchen wastewater enters the first chamber.
2. Solid waste is removed in the second chamber.
3. Oil and grease separate from the water in the third chamber.
4. Sedimentation allows soap components and solids to settle in the fourth chamber.
5. Oxygen is supplied to support biological processes in the fifth chamber.
6. Net-like structures support organic bacteria that consume carbon in the subsequent process.
7. The water passes through a sand filter, supplemented by plants.
8. Recycled water is collected for gardening or other suitable reuse.

Fish may be added to the recycled water to control mosquito larvae and other pests.

## 8. Methodology

The project was developed as a physical demonstration model supported by sensing and monitoring components.

1. **System planning:** The team identified community water issues and evaluated water management requirements.
2. **Water level implementation:** Water tank levels were divided into low, medium, and high ranges using wired LED indication.
3. **Water purity testing:** River water was tested using a TDS meter to determine the TDS value.
4. **Flow measurement:** YFS401 Hall-effect flow sensors were installed in the pipeline to measure pulse frequency and estimate water volume.
5. **Leakage monitoring:** Two flow sensors were connected to an Arduino UNO. Pulse frequency and travel time were used to identify normal flow, leakage, overflow, or no-flow conditions.
6. **Rainwater harvesting:** Roof-collected water was directed through pipes into a rainwater storage tank.
7. **Wastewater recycling:** An eight-chamber tank was constructed to remove solids, separate grease and oil, carry out sedimentation, provide oxygen, support biological treatment, and filter the water.
8. **Model construction:** Distribution pipes, household connections, lighting, sensor connections, and control components were assembled into the demonstration model.
9. **Result verification:** LEDs, TDS readings, LCD volume data, leakage graphs, rainwater collection, and recycled water output were examined to demonstrate system performance.

## 9. Key Features

- Low-cost and simple water level indication
- LED-based tank status monitoring
- TDS-based water purity testing
- Pulse-based pipeline flow measurement
- LCD display of measured water volume
- Detection of leakage, overflow, shortage, and no-flow conditions
- Identification of possible illegal water extraction
- Rooftop rainwater harvesting
- Overflow control and groundwater recharge
- Eight-stage wastewater recycling process
- Sand and plant-based filtration
- Recycled water suitable for irrigation and gardening
- Model expansion capability for distribution networks and smart-city applications

## 10. Results and Outcomes

### Water Level Indication

The demonstration confirmed that the LED indicator operated correctly:

- Low level illuminated the low LED.
- Medium and high levels illuminated the corresponding indicators.
- The LEDs accurately reflected tank filling and emptying.

### Water Purity

River water tested by the project showed a TDS value of **394 mg/L**, which the report considered suitable for drinking.

### Water Flow

The Hall-effect flow sensor transmitted data to the Arduino UNO, which processed the measurements and displayed water volume on the LCD.

### Leakage Detection

The leakage detection graph indicated that a high reading corresponded to leakage in the pipeline, while a low reading indicated that no leakage was present.

### Rainwater Harvesting

The rainwater harvesting system demonstrated collection and storage of roof runoff for later use. The report states that harvesting systems can operate effectively and store significant amounts of water.

### Wastewater Recycling

The eight-chamber recycling model produced clean recycled water suitable for:

- Gardening
- Irrigation
- Vehicle washing
- General non-potable reuse

The overflow pipe allows surplus water to enter a recharge well outside the tank system, supporting water return to the soil.

### Overall Outcome

The project demonstrated a method for regulating water pressure, water quality, distribution, and pollution-related concerns. It also provided immediate visual or graphical indications for leakage and water shortage.

## 11. My Contributions

Based on Gopinath K’s author profile, my documented contributions include:

- Planning the architectural artwork for the main model and recycling tank.
- Developing the project’s structural framework and construction approach.
- Contributing project ideas and implementation methodologies.
- Organizing project materials and establishing the project budget.
- Studying YFS401 water flow sensors and selecting the appropriate sensor for the model.
- Installing the water flow sensor and leakage detection connections to the Arduino UNO.
- Connecting LCD and LED components through the breadboard.
- Designing pipeline connections for individual houses.
- Constructing the house models and completing their battery and wire connections.
- Implementing the lighting arrangement for streets and houses.
- Designing and implementing the recycling tank with separate chamber configurations.
- Building the primary model and making its recycling tank operational.
