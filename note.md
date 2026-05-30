# Fermer Kredit Defolt Riski — Model Təhlili

## Məlumat Mənbələri
- Lending Club kredit dataseti (50,000 qeyd)
- NASA POWER API — aylıq yağış məlumatı (2015–2017 ortalama)
- SoilGrids API — azot əsaslı torpaq keyfiyyəti skorları
- NDVI Proxy — yağış və torpaq keyfiyyətindən əldə edilib

## Məlumat Emalı
- emp_title sütununda regex ilə fermer qeydləri filtrləndi
- 50,000 qeydin içindən 16 dəqiq fermer qeydi tapıldı
- addr_state lat/lon koordinatlarına çevrildi
- 4 məlumat mənbəyi bir datasetdə birləşdirildi

## Feature Engineering
- drought_flag: NDVI proxy 0.2-dən aşağıdırsa 1 (quraqlıq zonası)
- rainfall_deviation: milli ortalama yağışdan fərq
- soil_quality: SoilGrids-dən azot miqdarı (0-5 sm dərinlik)
- geo_risk_score: torpaq 40% + yağış 30% + NDVI 30% kompozit skoru
- ndvi_proxy: yağış 60% və torpaq 40% normallaşdırılmış birləşməsi

## Model Performansı
- Alqoritm: XGBoost Classifier
- AUC Skoru: 0.727
- Threshold: 0.55
- Default Recall: 0.56
- Default Precision: 0.37

## SHAP Təhlili
- grade və int_rate defoltun ən güclü göstəriciləridir
- drought_flag və geo_risk_score proqnozlara əhəmiyyətli töhfə verir
- Geospatial featurelər ümumi feature importance-nin 15 faizini təşkil edir

## Əsas Nəticələr
- Az yağışlı ştatlar daha yüksək defolt nisbəti göstərir
- Quraqlıq zonalarında risk skorları yüksəkdir
- Model kənd borcalanlarını hədəfləyən mikromaliyyə komandaları üçün faydalıdır

## Məhdudiyyətlər
- 50,000 nümunədə yalnız 16 dəqiq fermer qeydi tapıldı
- NDVI sintetik proxy-dir, real peyk məlumatı deyil
- Ştat səviyyəli koordinatlar təxminidir
