---
layout: single
title: "ECEN 340"
permalink: /ecen-340/
author_profile: true
---

# Circuit Design and Laboratory Work

This page documents selected circuit design and laboratory projects completed in ECEN 340 at Brigham Young University. My work includes circuit simulation, PCB design, hardware prototyping, and laboratory testing.

## Laser-tag Receiver/Transmitter

### Overview

For this project, I designed and simulated an optical receiver circuit using SPICE. After testing the design on a breadboard, I created the KiCad schematic and PCB layout that our group ultimately used for manufacturing.

My partner, Caden Smith, reviewed my PCB design. Then, we worked together to solder and test two boards. This project helped me better understand how a circuit progresses from simulation to a working physical design.

### SPICE Simulation (Receiver Only)

<!-- IMAGE PLACEHOLDER 1: Replace the filename below with your SPICE screenshot. -->

![SPICE simulation of filter circuit](/images/ecen-340/filter-spice.jpg)
![SPICE simulation Graphs](/images/ecen-340/spice-simulation-graphs.jpg)

*Figure 1. SPICE receiver schematic and simulated frequency response.*

**Design and analysis**

* **Objective:** Reduce noise from the power supply and surrounding environment while amplifying desired player frequencies.
* **My contribution:** I spent at least 15 hours developing and revising the receiver circuit in SPICE. I adjusted the filter corner frequencies to improve the passband and later changed component values to make the design practical to build.
* **Design approach:** Combined a voltage divider with two active band-pass filters and an additional high-pass filter to shape the circuit's frequency response.
* **Simulation:** Tested the circuit using multiple noise sources and analyzed the resulting signal. The simulated signal had a peak-to-peak voltage 0.4 V greater than that of the noise, which was greater than the 200mV requirement.
* **Revision:** I later adjusted several component values to make the circuit practical to build, including changing a 47 mF capacitor to 1 mF. This isn't shown in the simulation above, but we ultimately used 1 mF capacitors.
* **Key takeaway:** A receiver must account for source and environment noise while still amplifying the signal of interest.

### Breadboard Implementation and Testing

![Breadboard implementation of receiver and transmitter](/images/ecen-340/reciever_transmitter_breadboard.jpg)

*Figure 2. Breadboard implementation of the laser-tag receiver and transmitter.*

**Design and Testing**

* **Objective:** Build and test the receiver and transmitter circuits on a breadboard.
* **My contribution:** I worked with my group to build and troubleshoot the receiver and transmitter circuits. I corrected a reversed photodiode and replaced a faulty LED before completing our testing.
* **Implementation:** We built the receiver across two breadboards using MCP6002 operational amplifiers and a photodiode. The transmitter required surface-mount soldering an LED driver chip onto a breakout board.
* **Receiver testing:** We tested the receiver at 1250 Hz, 2000 Hz, and 3636 Hz using oscilloscope data and FFT analysis. At a sampling rate of 100 kHz, the receiver achieved a signal-minus-noise magnitude of 0.333 V and a flatness value of 0.353, passing the required tests.
* **Transmitter testing:** We measured the voltage across a 1 Ω sense resistor. The 2000 Hz FFT voltage-spectrum magnitude was approximately 77.6 mV, corresponding to a current-spectrum magnitude of 77.6 mA through the LED. This is not a measurement of average LED current.
* **Troubleshooting:** Initially, our receiver wasn't detecting any signal because the photodiode was reversed. We also had to replace a faulty LED in our transmitter.
* **Key takeaway:** Building the circuit showed me that a working simulation doesn't always translate directly into working hardware. Troubleshooting physical connections was an important part of the process.

![Annotated breadboard receiver FFT](/images/ecen-340/breadboard_receiver_fft.png)

*Figure 3. FFT reconstructed from our original breadboard oscilloscope data (scope_12.csv) using Python. The receiver detected all three player frequencies and achieved a signal-minus-noise magnitude of 0.333 V.*

**Receiver Measurement Calculations**

We used FFT analysis to measure the signal magnitude at each of the three player frequencies. After excluding the desired signals and their harmonics, we identified the largest remaining noise peak.

The signal-minus-noise magnitude was calculated by subtracting the largest noise peak from the weakest player signal:

$$
V_S - V_N = V_{\text{weakest signal}} - V_{\text{largest noise}}
$$

We also calculated the flatness across the three player frequencies:

$$
\text{Flatness} = \frac{V_{\max} - V_{\min}}{V_{\text{avg}}}
$$

Our breadboard achieved a signal-minus-noise magnitude of 0.333 V and a flatness value of 0.353, below the maximum allowed value of 0.707.

### KiCad Schematic

![KiCad schematic](/images/ecen-340/pcb_schematic.jpg)

*Figure 4. Final KiCad schematic used for our manufactured PCB.*

**Design and Analysis**

* **Objective:** Convert our tested receiver and transmitter circuits into a schematic for PCB manufacturing.
* **My contribution:** I created my own KiCad schematic using the receiver design I had developed in SPICE. Caden reviewed my design, and we decided to use it for our final PCB.
* **Design approach:** Organized the receiver's amplification and filtering stages alongside the LED transmitter circuit. I also assigned the appropriate component symbols and footprints.
* **Design specifications:** Designed around a 3.3 V power supply, with the receiver intended to detect player frequencies from 1250 Hz to 3636 Hz.
* **Verification:** Checked the component connections and pin assignments before transferring the schematic into the PCB layout.
* **Key takeaway:** Creating the schematic taught me to consider the actual components we would use, rather than only their electrical behavior in simulation.

### PCB Design and 3D Rendering

![KiCad PCB layout](/images/ecen-340/pcb.jpg)

*Figure 5. KiCad PCB layout showing component placement and routed copper traces.*

![KiCad PCB 3D rendering](/images/ecen-340/pcb_3d.png)

*Figure 6. Three-dimensional rendering used to inspect the PCB before manufacturing.*

**PCB Design and Layout**

* **Objective:** Convert our KiCad schematic into a PCB layout that would fit inside the laser-tag housing.
* **My contribution:** I designed the PCB layout in KiCad, selecting component footprints and routing the traces. Caden reviewed my layout before we decided to use it for manufacturing.
* **Board specifications:** Designed a 74 × 32 mm PCB containing 33 components and 72 pads. The minimum trace width was 0.305 mm, and the minimum track clearance was 0.713 mm.
* **Verification:** Used KiCad's 3D viewer to inspect the physical layout. We then generated the Gerber and drill files, checked their rendering through JLCPCB, and submitted the design for manufacturing.
* **Key takeaway:** PCB design taught me that physical constraints matter just as much as the electrical connections. Component footprints and trace routing required more attention than I initially expected.


### Final PCB Assembly (Front)

![Front of assembled PCB](/images/ecen-340/pcb_soldered_front.JPG)

*Figure 7. Front of our assembled PCB after soldering the components.*

**Assembly and Testing**

* **Objective:** Assemble our manufactured PCB and verify that the receiver worked with the actual components.
* **My contribution:** I purchased the components based on the values selected during our design process. Caden and I then worked together to solder two boards and check their connections using a multimeter.
* **Implementation:** We populated the PCB with the required components, including the photodiode and operational amplifiers. We also checked component values before soldering to make sure they were close to our design specifications.
* **Receiver testing:** Using oscilloscope data and FFT analysis, our final PCB achieved a signal-minus-noise magnitude of 0.335 V and a flatness value of 0.353, passing the required receiver tests.
* **Key takeaway:** This process helped me understand how important component selection and physical assembly are when converting a design into working hardware.

![Annotated final PCB receiver FFT](/images/ecen-340/pcb_receiver_fft.png)

*Figure 8. FFT reconstructed from our original PCB oscilloscope data (lab4_pcbr11.csv) using Python. The receiver detected all three player frequencies, achieving a signal-minus-noise magnitude of 0.335 V.*

**Final Receiver Measurements**

| Measurement | Result |
|---|---|
| Signal at 1250 Hz | 0.669 V |
| Signal at 2000 Hz | 0.665 V |
| Signal at 3636 Hz | 0.458 V |
| Largest noise peak at 6250 Hz | 0.123 V |
| Signal minus noise | 0.335 V |
| Flatness | 0.353 |
| Sampling rate | 100 kHz |

The weakest signal occurred at 3636 Hz. After subtracting the largest noise magnitude, we obtained:

$$
V_S - V_N = 0.458 - 0.123 = 0.335 \text{ V}
$$

Our flatness was:

$$
\text{Flatness} = \frac{0.669 - 0.458}{(0.669 + 0.665 + 0.458)/3} \approx 0.353
$$

Our receiver passed the required signal-strength and flatness tests. Our breadboard achieved a signal-minus-noise magnitude of 0.333 V, while our final PCB achieved 0.335 V. I was pleased that the PCB maintained nearly identical performance after manufacturing and assembly.

### Final PCB Assembly (Back)

![Back of assembled PCB](/images/ecen-340/pcb_soldered_back.JPG)

*Figure 9. Back of our assembled PCB showing the soldered components and connections.*

**Assembly and Transmitter Testing**

* **Objective:** Complete the PCB assembly and verify that the transmitter operated correctly.
* **My contribution:** Caden and I soldered the components onto our boards and used a multimeter to check continuity. We then tested the completed circuits using an oscilloscope.
* **Testing approach:** We measured the voltage across a 1 Ω sense resistor in series with the LED. This allowed us to infer the LED current from the measured voltage.
* **Transmitter testing:** At 2000 Hz, our FFT analysis showed a voltage-spectrum magnitude of approximately 65.7 mV. With a 1 Ω sense resistor, this corresponds to a current-spectrum magnitude of 65.7 mA. This is the magnitude of the 2000 Hz current component, not the average LED current.
* **Result:** Our transmitter passed its automated tests. The measured current-spectrum magnitude was lower than the 77.6 mA we observed on the breadboard.
* **Key takeaway:** I learned that even when two circuits are based on the same design, their measured performance can differ. We noticed variations between LED components, which is something I would investigate further if we revisited the design.

![Final PCB transmitter FFT](/images/ecen-340/pcb_transmitter_fft.png)

*Figure 10. FFT reconstructed from our original transmitter oscilloscope data (msv25.csv) using Python. The 2000 Hz voltage-spectrum magnitude was 65.7 mV across a 1 Ω sense resistor, corresponding to a current-spectrum magnitude of 65.7 mA.*

## Tools and Technical Skills

* **Circuit simulation:** SPICE for circuit modeling, frequency-response analysis, and testing different design choices.
* **PCB design:** KiCad for schematic capture, component footprint selection, and PCB layout.
* **Laboratory instrumentation:** Oscilloscope and function generator for circuit testing, along with FFT analysis for measuring signal strength.
* **Circuit prototyping:** Breadboarding, component selection, and troubleshooting.
* **PCB assembly:** Through-hole and surface-mount soldering, along with multimeter continuity testing.

## Design Journey

This project has helped me connect circuit theory with physical implementation and laboratory testing.

**What I Learned:** One of the biggest things I learned was that engineering design is iterative. I spent at least 15 hours trying to get our SPICE simulation to meet the specifications. Even after getting a working simulation, we encountered problems when building the physical circuit. I realized that a successful simulation doesn't necessarily mean the circuit will work when built. There is still a lot of troubleshooting involved.

**New Skills:** Through EC EN 340, I've learned how to simulate circuits in SPICE and troubleshoot them on a breadboard. I've also learned how to use KiCad to design a PCB and prepare it for manufacturing. At the beginning of the semester, I had very little experience with this process. Now, I've been able to take a circuit from simulation all the way to a working PCB.

**Utilizing Feedback:** Based on feedback from my portfolio checkpoints, I made several revisions to better demonstrate our circuit's performance. First, I added annotated FFT plots from our actual oscilloscope measurements. I also explained how we calculated the receiver's signal-minus-noise magnitude and frequency-response flatness. For the transmitter, I clarified how we used a 1 Ω sense resistor to infer the current-spectrum magnitude rather than directly measuring the average LED current.

Furthermore, I made my individual contributions clearer throughout the portfolio. I also separated our PCB design and fabrication work from the electrical testing we completed after the boards arrived. These changes helped me better communicate what we accomplished and how we verified that our circuits worked.

**Final Reflection:** I was especially pleased that our final PCB performed almost identically to our breadboard. Our receiver achieved a signal-minus-noise magnitude of 0.335 V and passed the required tests. More importantly, I've gained confidence in my ability to work through engineering problems. I still have a lot to learn, but I feel much more comfortable approaching circuit design than I did at the beginning of the semester.


## BYU AIMS
![BYU Statue](/images/ecen-340/byu_aims.png)

### Spiritually Strengthening
Being a part of this class has been spiritually strengthening to me in a number of different ways. First, I've come to appreciate my connection with God more through difficult times. I've felt confidence and security in being grounded in a set of religious beliefs. I've also felt inspiration at times that has helped me complete projects. Lastly, I've come to appreciate my divine worth as a son of God more, knowing that this class is just a small snapshot of the learning that I will continue to do in this life and into eternity.
### Intellectually Enlarging
This class has been intellectually enlarging because it has greatly grown my confidence in the design process. I've gained more tools to take things from theory to simulations to physical implementation, all the way to fabrication. Actually implementing this process through the laser tag board has been very enlightening. For example, I've learned specific tools on how to troubleshoot SPICE simulations during the laser-tag lab. I've also learned how to use physical instrumentation to troublshoot circuits. All in all, I feel like I have learned how to learn more, and my understanding has expanded.
### Character Building
This class has been beneficial for me because it's been very humbling. I realize that while I am a very capable engineer, I am far from the best, and that's OK. My goal isn't to be the best engineer, but to be a good human being who contributes to my God, my family, and my company. And perhaps a more important attribute than being the best academically is kindness. Being able to work as a team and slow down to love people often goes a lot farther than simply understanding deep conceptual issues. This class has taught me to never let a problem to be solved become more important than a person to be loved.
### Leading to Lifelong Learning and Service 
Throughout my time in this class, I've been continually amazed and impressed by my classmates. During junior year, everyone has so many commitments. However, I've seen so many classmates stop what they are doing to tutor me. This is one of the primary reasons why I have been successful this year. In turn, I've tried to emmulate their actions. I've enjoyed turtoring my friends in their sophmore classes. I'm realizing that a fulfilling life is marked by having an outward focus.

## AI Assistance Disclosure

I used ChatGPT (OpenAI) to help organize and revise portions of this portfolio, improve technical explanations, and generate annotated FFT plots using Python from our original oscilloscope CSV measurements.

I reviewed the writing to make sure it accurately represented my experience and checked the technical measurements against our laboratory results. The engineering design, physical circuit implementation, and testing were completed by me and my classmates.