## 📅 Meeting Details
- **Title**: Meeting 19 June – Sanity Check of Number of Iteration  
- **Date**: 19 June 2025  
- **Time**: 16:00 (CET)  
---

## 👥 Attendees
- Munia  
- Mohamed

---

## 📌 Agenda
1. Review of current iteration calculation logic  
2. Comparison with theoretical query calculation  
3. Discussion on impact of `n_pop` and `shift_set`  
4. Update TWIST-STBA formula for `num_iters`
5. Review the reason of low SSIM and slightly high LPIPS

---

## 🗣️ Discussion Summary


Here's your exact content, formatted properly as a **Markdown snippet** with no text changes—just indentation, line breaks, and clarity for clean rendering:

````markdown
## Goal: Verify if this formula correctly reflects total queries over all image shifts and population samples per iteration.

## Clarification:
The real query count T follows the formula:  
**Total Queries = num_iters × Number of Shifts × (1 Success Check + Population Size)**  
This limited the total attack iterations unfairly.

So to stay within query budget, we rearranged:  
```python
num_iters = max_queries / (n_pop × len(shift_set))
````

**Observation**: When `n_pop = 10` and `len(shift_set) = 9`, this results in very few iterations (e.g., \~11 for 1000 queries), reducing optimization steps.

---

## Decisions Made

* Change the number of iterations formula
* Make sure the final adversarial example is being created from the original `X_high` and `X_low`, not the intermediate perturbed one.






- **Issue**: The `num_iters` calculated was not properly imposed. It was following the below equation-

##Goal: Verify if this formula correctly reflects total queries over all image shifts and population samples per iteration.

##Clarification:
The real query count T follows the formula:
Total Queries=num_iters×Number of Shifts×(1 Success Check+Population Size) 
This limited the total attack iterations unfairly.
So to stay within query budget, we rearranged:
num_iters = max_queries / (n_pop × len(shift_set))
Observation: When n_pop = 10 and len(shift_set) = 9, this results in very few iterations (e.g., ~11 for 1000 queries), reducing optimization steps.

##Decisions Made
change the number of iterations formula
make sure the final adversarial example is being created from the orginal X_high and low not the intermediate perturbuted one.






