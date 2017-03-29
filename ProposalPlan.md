# 1. Problem Description
* Intro
  * Privacy --> Encryption --> Photography --> DSLR
* Context
  * Journalists (Wired-Artikel) & Medicine
* Status Quo
  * Demand but no SOTA (Journalists)
* Problem
  * Cameras doesn't support now days this technique 
  * Medical staff uses private devices
* Why
  * Law (Privacy in medicine)
  * Needs skills (not out of the box) & not universal
  * Journalists --> dictatorial Regimes (Warzones)
* Unknown
  * HW or SW --> no best practice
* What could be improved
  * There is a ML-module
    * not universal 
    * weak encryption
    * no plausible deniability
* Goal
  * To find a way which can evolve to a best practice

# 2. Expected Results
* General goal definition
### Ways
1. ML - Software
    1. Known:
        1. How does ML encryption work
        2. Performance (Depending on the used Algorithm)
        3. Plausible deniability
    2. Created
        1. Modul
        2. Algorithm
2. SD-Card FPGA
    1. Known:
        1. How does FPDA-SD interface perform in a DSLR-Camera
        2. Performance
        3. Plausible deniability
    2. Created
        1. HW (SD-Card with FPGA)
        2. Algorithm
3. Smartphone + WiFi-SD
    1. Known
        1. How to transfer Images from DSLR to smartphones
        2. How to delete
        3. Performance
        4. Plausible deniability
    2. Created
        1. Smartphone Setup
        2. Chain
4. Intel Edison
    1. Put a whole PC between the mass storage and the Camera

# 3. Method
* How?
  * Prototyping
  * Evaluation (comparison (performance, ...))
* Sequence of TODOs