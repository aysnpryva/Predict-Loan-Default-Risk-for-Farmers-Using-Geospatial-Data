# 🌾 Fermer Kredit Defolt Riski — Geospatial ML Layihəsi

## Layihə Haqqında
Bu layihə kənd təsərrüfatı kredit məlumatlarını peyk və torpaq məlumatları
ilə birləşdirərək fermerlərin kredit defolt riskini proqnozlaşdırır.

## Problem
Mikromaliyyə təşkilatları kənd borcalanlarına kredit verərkən ənənəvi maliyyə
göstəriciləri ilə yanaşı quraqlıq riski, torpaq keyfiyyəti və yağış miqdarını
da nəzərə almalıdır. Bu layihə həmin amilləri avtomatik olaraq modeldə birləşdirir.

## İstifadə Edilən Texnologiyalar
- pandas, numpy — məlumat emalı
- requests — NASA və SoilGrids API
- xgboost — risk modelləşdirməsi
- shap — model izahı
- matplotlib — dashboard vizuallaşdırması

## Məlumat Mənbələri
1. Lending Club — fermer kredit qeydləri və defolt etiketi
2. NASA POWER API — aylıq yağış və temperatur məlumatı
3. SoilGrids API — torpaq keyfiyyəti
4. NDVI Proxy — yağış və torpaq əsasında bitki indeksi

## Pipeline
Xam Məlumat → NASA API → SoilGrids API → Feature Engineering → XGBoost → SHAP → Dashboard

## Model Nəticələri
- AUC: 0.727
- Default Recall: 0.56
- Default Precision: 0.37
- Threshold: 0.55

## Əsas Tapıntılar
- Kredit reytinqi və faiz dərəcəsi ən güclü risk göstəriciləridir
- Quraqlıq bayrağı və geo risk skoru modeldə real töhfə verir
- Az yağışlı ştatlar daha yüksək defolt nisbəti göstərir

## Necə İşlətmək Olar
1. Kaggle-da notebook-u aç
2. Lending Club datasetini əlavə et
3. Bütün hücrələri ardıcıl run et
4. risk_dashboard.png output-da görünəcək
