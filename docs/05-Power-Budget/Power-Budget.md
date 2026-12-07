---
title: Power Budget
---

## Overview
This power budget was a critical step in creating our product. By calculating the current taken by each component, we can determine whether or not we have enough power to ensure proper operations, within a 25% safety margin. 

> Power Budget can be found below.

![budget1](PwrBudg1.png){style width:"350" height:"300;"}

![budget2](PwrBudg2.png){style width:"350" height:"300;"}

![budget3](PwrBudg3.png){style width:"350" height:"300;"}

## Conclusions

From the prepared Power Budget, it can be determined that a 9V battery is not enough to operate the speaker. Therefore, a wall-based power supply will be needed. This is informative for both our current design, and for potential future iterations on the design. To determine this, the amount of current draw per component was totaled up, and since the total current draw was lower than what the battery could provide, it was necessary to use the barrel-jack instead. Additionally, if the current draw exceeded what the voltage regulator was rated for, then that would have to be swapped out.

## Resouces

The power budget as a PDF download is available [*here*](PowerBudget304.pdf), and a Microsoft Excel Sheet [*here*](PowerBudget304.xlsx).
