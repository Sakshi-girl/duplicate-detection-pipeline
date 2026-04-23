# Duplicate Detection Pipeline

**Authors:** Sakshi Ausekar, Riya  
**Created on:** 23 April 2026  

---

## Overview
We propose a 4-stage pipeline for detecting duplicate images efficiently:

### Stage 1 – Regex
- match → DUPLICATE

### Stage 2 – pHash
- ≥ HIGH → DUPLICATE  
- ≤ LOW → NOT duplicate  
- else → continue  

### Stage 3 – ORB (MAIN ENGINE)
- high confidence → DUPLICATE  
- low confidence → NOT duplicate  
- medium → continue  

### Stage 4 – SigLIP (ONLY FOR AMBIGUOUS)
- ≥ threshold → DUPLICATE  
- else → NOT duplicate  

---

## Notes
- Designed collaboratively by Sakshi Ausekar and Riya
- Focus: speed + accuracy balance
- ORB is the core decision stage