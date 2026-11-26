dataset 
https://www.kaggle.com/datasets/karansarpal/fremtpl2-french-motor-tpl-insurance-claims

| Column | Meaning |
|---|---|
| IDpol |  policy ID |
| ClaimNb | number of claims during exposure |
| Exposure | exposure period in years |
| VehPower | vehicle power |
| VehAge | vehicle age |
| DrivAge | driver age |
| BonusMalus | bonus/malus score |
| VehBrand | vehicle-brand category |
| VehGas | fuel type|
| Area | density category from rural to urban |
| Density | population density |
| Region | policy region |
| ClaimAmount | claim cost in the severity table |

## ۳. شاخص‌های کلیدی
| شاخص | فرمول |
|---|---|
| فرکانس خسارت | مجموع ClaimNb ÷ مجموع Exposure |
| شدت خسارت | مجموع ClaimAmount ÷ تعداد خسارت‌ها |
| هزینه‌ی کل خسارت | مجموع ClaimAmount |
| هزینه‌ی خالص ریسک | مجموع ClaimAmount ÷ مجموع Exposure |
