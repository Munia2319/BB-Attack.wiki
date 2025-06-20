# 📝 Meeting Wiki: 19 June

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

- **Issue**: The `num_iters` calculated was not properly imposed 
  ```python
  num_iters = int(args.max_queries / (args.n_pop * len(args.shift_set)))
