## Models and their scores 

### Using the R2 score - 
from SciKitLearn "Best possible score is 1.0 and it can be negative (because the model can be arbitrarily worse). In the general case when the true y is non-constant, a constant model that always predicts the average y disregarding the input features would get an R2 score of 0.0." 

* Standard model 
  * F10.7, Kp Score:  0.7033
* Solar Variations
  * Sunspot number Score:  0.5341
  * Solar Irradiance Score:  0.8328
  * Lynman-Alpha Score:  0.8016
  * Mg Core2Wing Score:  0.4628
* Geomagnetic Variations
  * Ap Score:  0.7031
  * AE Score:  0.6741
  * Sym-H Score:  0.6880
* Other combos 
  * Solar Lyman-Alpha and Geo Ap Score:  0.8015
  * Solar Lyman-Alpha Geo Sym-H Score:  0.8314
  * Solar irradiance Geo Ap Score:  0.8329
  * **Solar irradiance Geo Sym-H Score:  0.8480**

### The Mean Absolute Percentage Error 

* Standard model 
  * F10.7, Kp _Mean Absolute Percentage Error:_ 0.48
* Solar Variations
  * Sunspot number _Mean Absolute Percentage Error:_  0.63
  * **Solar Irradiance _Mean Absolute Percentage Error:_  0.37**
  * **Lyman-Alpha _Mean Absolute Percentage Error:_  0.37**
  * Mg Core2Wing _Mean Absolute Percentage Error:_  0.74
* Geomagnetic Variations
  * Ap _Mean Absolute Percentage Error:_  0.48
  * AE _Mean Absolute Percentage Error:_  0.51
  * Sym-H _Mean Absolute Percentage Error:_  0.50
* Other combos 
  * **Solar Lyman-Alpha and Geo Ap _Mean Absolute Percentage Error:_  0.37**
  * Solar Lyman-Alpha Geo Sym-H _Mean Absolute Percentage Error:_  0.39
  * **Soar Irradiance Geo Ap _Mean Absolute Percentage Error:_  0.37**
  * **Solar Irradiance Geo Sym-H _Mean Absolute Percentage Error:_  0.37**

## Standard model used 
Features = ["DAILY_F10.7_", "MagTime","SLat", "3-H_KP*10_"]

_Mean Absolute Error:_  0.42153405692359686  kg/m^3.

_Mean Absolute Percentage Error:_ 0.48035833029178693

Score:  0.7032938829739246 (but this one looks like it captured storms better?)

Importance 
* Variable: DAILY_F10.7_         Importance: 0.65
* Variable: MagTime              Importance: 0.11
* Variable: month                Importance: 0.1
* Variable: SLat                 Importance: 0.05
* Variable: 3-H_KP*10_           Importance: 0.05
* Variable: day                  Importance: 0.03

## Variation Sunspot number 

Features = ["DAILY_SUNSPOT_NO_", "MagTime","SLat", "3-H_KP*10_"] 

_Mean Absolute Error:_  0.5409148211519249  kg/m^3.

_Mean Absolute Percentage Error:_  0.6330744500669149

Score:  0.5341096150778781

Importance 
* Variable: DAILY_SUNSPOT_NO_    Importance: 0.56
* Variable: month                Importance: 0.15
* Variable: MagTime              Importance: 0.12
* Variable: day                  Importance: 0.06
* Variable: 3-H_KP*10_           Importance: 0.06
* Variable: SLat                 Importance: 0.05

## Variation Solar Irradiance 
Features = ["irradiance (W/m^2/nm)", "MagTime","SLat", "3-H_KP*10_"]

_Mean Absolute Error:_  0.3130692862906143  kg/m^3.

_Mean Absolute Percentage Error:_  0.3728600209866717

Score:  0.8328269439644225

Importance
* Variable: irradiance (W/m^2/nm) Importance: 0.74
* Variable: MagTime              Importance: 0.1
* Variable: month                Importance: 0.05
* Variable: SLat                 Importance: 0.05
* Variable: 3-H_KP*10_           Importance: 0.05
* Variable: day                  Importance: 0.02

## Variation Solar Lynman-Alpha
Features = ["SOLAR_LYMAN-ALPHA_W/m^2", "MagTime","SLat", "3-H_KP*10_"]

_Mean Absolute Error:_  0.32949411913590343  kg/m^3.

_Mean Absolute Percentage Error:_  0.36581225421713937

Score:  0.8015940018302746

Importance: 
* Variable: SOLAR_LYMAN-ALPHA_W/m^2 Importance: 0.72
* Variable: MagTime              Importance: 0.11
* Variable: month                Importance: 0.05
* Variable: SLat                 Importance: 0.05
* Variable: 3-H_KP*10_           Importance: 0.05
* Variable: day                  Importance: 0.02


## Solar Variation Mg Core2Wing
Features = ["mg_index (core to wing ratio (unitless))", "MagTime","SLat", "3-H_KP*10_"]

_Mean Absolute Error:_  0.6326271834890262  kg/m^3.

_Mean Absolute Percentage Error:_  0.7403309558363677

Score:  0.462849334459951

Importance: 
* Variable: mg_index (core to wing ratio (unitless)) Importance: 0.72
* Variable: MagTime              Importance: 0.1
* Variable: month                Importance: 0.06
* Variable: SLat                 Importance: 0.05
* Variable: 3-H_KP*10_           Importance: 0.05
* Variable: day                  Importance: 0.03

## Geomagnetic proxy variations Ap
Features = ["DAILY_F10.7_", "MagTime","SLat", "3-H_AP_nT"]

_Mean Absolute Error:_  0.4215253277924681  kg/m^3.

_Mean Absolute Percentage Error:_  0.4802507293441069

Score:  0.7031068418497248

Importance: 
* Variable: DAILY_F10.7_         Importance: 0.65
* Variable: MagTime              Importance: 0.11
* Variable: month                Importance: 0.1
* Variable: SLat                 Importance: 0.05
* Variable: 3-H_AP_nT            Importance: 0.05
* Variable: day                  Importance: 0.03

## Geomagnetic proxy variations AE
Features = ["DAILY_F10.7_", "MagTime","SLat", "1-M_AE_nT"]

_Mean Absolute Error:_  0.44744237256497577  kg/m^3.

_Mean Absolute Percentage Error:_  0.5129012368826624

Score:  0.6741514575734722

Importance: 
* Variable: DAILY_F10.7_         Importance: 0.66
* Variable: MagTime              Importance: 0.11
* Variable: month                Importance: 0.1
* Variable: SLat                 Importance: 0.05
* Variable: day                  Importance: 0.04
* Variable: 1-M_AE_nT            Importance: 0.03

## Geomagnetic proxy variations Sym-H
Features = ["DAILY_F10.7_", "MagTime","SLat", "SYM/H_INDEX_nT"]

_Mean Absolute Error:_  0.43405258040051303  kg/m^3.

_Mean Absolute Percentage Error:_  0.4983406407786593

Score:  0.6880645205262559

Importance: 
* Variable: DAILY_F10.7_         Importance: 0.65
* Variable: MagTime              Importance: 0.11
* Variable: month                Importance: 0.1
* Variable: SYM/H_INDEX_nT       Importance: 0.06
* Variable: SLat                 Importance: 0.05
* Variable: day                  Importance: 0.03

## Solar Lyman-Alpha and Geo Ap
Features = ["SOLAR_LYMAN-ALPHA_W/m^2", "MagTime","SLat", "3-H_AP_nT"]

_Mean Absolute Error:_  0.3295824415707225  kg/m^3.

_Mean Absolute Percentage Error:_  0.36601025680803195

Score:  0.8015365183609222

Importance
* Variable: SOLAR_LYMAN-ALPHA_W/m^2 Importance: 0.72
* Variable: MagTime              Importance: 0.11
* Variable: month                Importance: 0.05
* Variable: SLat                 Importance: 0.05
* Variable: 3-H_AP_nT            Importance: 0.05
* Variable: day                  Importance: 0.02

## Solar Lyman-Alpha Geo Sym-H
features = ["SOLAR_LYMAN-ALPHA_W/m^2", "MagTime","SLat", "SYM/H_INDEX_nT"]

_Mean Absolute Error:_  0.3273013197400665  kg/m^3.

_Mean Absolute Percentage Error:_  0.39124408530106836

Score:  0.8314174704784173

Importance: 
Variable: SOLAR_LYMAN-ALPHA_W/m^2 Importance: 0.72
Variable: MagTime              Importance: 0.1
Variable: SYM/H_INDEX_nT       Importance: 0.06
Variable: month                Importance: 0.05
Variable: SLat                 Importance: 0.05
Variable: day                  Importance: 0.02

## Solar irradiance Geo Ap
Features = ["irradiance (W/m^2/nm)", "MagTime","SLat", "3-H_AP_nT"] 

_Mean Absolute Error:_  0.313037012665799  kg/m^3.

_Mean Absolute Percentage Error:_  0.3727527646069353

Score:  0.8329013073059134

Importance: 
* Variable: irradiance (W/m^2/nm) Importance: 0.74
* Variable: MagTime              Importance: 0.1
* Variable: month                Importance: 0.05
* Variable: SLat                 Importance: 0.05
* Variable: 3-H_AP_nT            Importance: 0.05
* Variable: day                  Importance: 0.02

## Solar irradiance Geo Sym-H
Features = ["irradiance (W/m^2/nm)", "MagTime","SLat", "SYM/H_INDEX_nT"]

_Mean Absolute Error:_  0.3112597114476965  kg/m^3.

_Mean Absolute Percentage Error:_  0.37376204167103605

Score:  0.8479718758417708

Importance: 
* Variable: irradiance (W/m^2/nm) Importance: 0.74
* Variable: MagTime              Importance: 0.1
* Variable: SYM/H_INDEX_nT       Importance: 0.06
* Variable: month                Importance: 0.04
* Variable: SLat                 Importance: 0.04
* Variable: day                  Importance: 0.02