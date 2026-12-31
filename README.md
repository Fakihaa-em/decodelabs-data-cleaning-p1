# Project 1: Data Cleaning & Preparation (DecodeLabs)

## Objective
Clean a raw order dataset by handling missing values, duplicates and incorrect formats.

## Files
- Cleaned_Order.xlsx: Clean_Data, Validation and Change_Log sheets
- Change_Log.pdf: record of every change and observation
- Validations.png: validation results screenshot

## Summary of results
- Rows: 1,200 (unchanged)
- Blank CouponCode values set to "None": 309
- Duplicate OrderIDs: 0
- Invalid dates: 0
- TotalPrice mismatches: 0

## Observations (not changed)
- 891 coupon orders show no discount in TotalPrice
- ItemsInCart differs from Quantity in 1,000 rows
- 237 Pending orders have tracking numbers
