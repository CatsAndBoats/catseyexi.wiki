
Values not listed below are unchanged from their origin.  
Adoulin weapon skill changes are NOT live on CatsEyeXI.  
You can find the rest of the weapon skill formulas here;  
https://github.com/CatsAndBoats/catseyexi/tree/mods/scripts/globals/weaponskills
--
### Archery
<details><summary> Apex Arrow </summary> 

 * Adjusted AGI mod. 

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.agi_wsc = 0.0 + (player:getMerit(xi.merit.APEX_ARROW) * 0.17)`      |   `params.agi_wsc = .98` |                                     

</details>
<details><summary> Empyreal Arrow </summary>

* Raised STR mod.
* Raised AGI mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
| `params.str_wsc = .16  ` | `params.str_wsc = .20  `|
|  `params.agi_wsc = .25`      |   `params.agi_wsc = .50` |  
|      `params.atk100 = 1`                   |       `params.atk100 = 2`                       |
|  `params.atk200 = 1`  |  `params.atk200 = 2`  |
|  `params.atk300 = 1`  | `params.atk300 = 2`                  

</details>
<details><summary> Namas Arrow </summary>

* Raised FTP mod.
* Raised STR mod.
* Raised AGI mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 2.75`   | `params.ftp100 = 3` | 
|  `params.ftp200 = 2.75`  | `params.ftp200 = 3`   |   
|  `params.ftp300 = 2.75`  | `params.ftp300 = 3`   |  
|  `params.str_wsc = 0.4`      |   `params.str_wsc = 0.6` |  
| `params.agi_wsc = 0.4` | `params.agi_wsc = 0.6` |                  

</details>



### Axe
<details><summary> Decimation </summary>

* Raised FTP mod.
* Raised STR mod.
* Raised ATK mod.
* Removed accuracy penalty. "Accuracy varies with TP"

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 1.25`   | `params.ftp100 = 1.75` | 
|  `params.ftp200 = 1.25`  | `params.ftp200 = 1.75`   |   
| `params.ftp300 = 1.25`  | `params.ftp300 = 1.75`      |   
|  `params.str_wsc = 0.5`      |   `params.str_wsc = 1.2` |                                     
|       `params.acc100 = 0.8`                                   |  `params.acc100 = 1.0`                       |
|     `params.acc200 = 0.9`                     |                      `params.acc200 = 1.0`           |
|      `params.atk100 = 1.0`                   |       `params.atk100 = 1.1`                       |
|  `params.atk200 = 1.0`  |  `params.atk200 = 1.1`  |
|  `params.atk300 = 1.0`  | `params.atk300 = 1.1`

</details>
<details><summary> Onslaught </summary>

* Raised DEX mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.dex_wsc = 0.6`   | `params.dex_wsc = 1.2` | 
|  `params.atk100 = 1`  | `params.atk100 = 1.5`   |   
| `params.atk200 = 1`  | `params.atk200 = 1.5`      |   
|  `params.atk300 = 1`      |   `params.atk300 = 1.5` |          

</details>
<details><summary> Primal Rend </summary>

* Raised CHR mod.
* Raised DEX mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.chr_wsc = 0.3`   | `params.chr_wsc = 1.2` | 
|  `params.dex_wsc = 0.0`  | `params.dex_wsc = 0.6`   |   


</details>
<details><summary> Ruinator </summary>

* Raised FTP mod.
* Raised STR mod.
* Removed accuracy penalty. "Accuracy varies with TP"
* A small boost to attack modifier.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 1.08`   | `params.ftp100 = 1.25` | 
|  `params.ftp200 = 1.08`  | `params.ftp200 = 1.25`   |   
| `params.ftp300 = 1.08`  | `params.ftp300 = 1.25`      |   
|  `params.str_wsc = 0.17`      |   `params.str_wsc = 0.85` |                                     
|       `params.acc100 = 0.8`                                   |  `params.acc100 = 1.0`                       |
|     `params.acc200 = 0.9`                     |                      `params.acc200 = 1.0`           |
|      `params.atk100 = 1.1`                   |       `params.atk100 = 1.2`                       |
|  `params.atk200 = 1.1`  |  `params.atk200 = 1.2`  |
|  `params.atk300 = 1.1`  | `params.atk300 = 1.2`
</details>

### Club
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>

### Dagger
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>

### Great Axe
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>

### Great Katana
<details><summary> Tachi: Geckko </summary>

* Adjusted FTP mod.
* Raised STR mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 1.5625`   | `params.ftp100 = 1.75` | 
| `params.ftp200 = 1.88` | `params.ftp200 = 1.88` |
|  `params.ftp300 = 2.5`  | `params.ftp300 = 2.0`   |   
| `params.str_wsc = 0.75`  | `params.str_wsc = 1.0`      |   
|  `params.atk100 = 2`      |   `params.atk100 = 2.2` |                                     
|       `params.atk200 = 2`                                   |  `params.atk200 = 2.2`                       |
|     `params.atk300 = 2`                     |                      `params.atk300 = 2.2`           |

</details>
<details><summary> Tachi: Kasha </summary>

* Raise FTP mod.
* Adjusted STR mod.
* Raise ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 1.56`   | `params.ftp100 = 2` | 
|  `params.ftp200 = 1.88`  | `params.ftp200 = 2.6875`   |   
| `params.ftp300 = 2.5`  | `params.ftp300 = 4.125`      |   
|  `params.str_wsc = 0.75`      |   `params.str_wsc = 0.5` |                                     
|       `params.atk100 = 1.5`                                   |  `params.atk100 = 1.65`                       |
|     `params.atk200 = 1.5`                     |                      `params.atk200 = 1.65`           |
|      `params.atk300 = 1.5`                   |       `params.atk300 = 1.65`                       |

</details>
<details><summary> Tachi: Rana </summary>

* Raised FTP mod.
* Raised STR mod.
* Raised ACC mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 1`   | `params.ftp100 = 2` | 
|  `params.ftp200 = 1`  | `params.ftp200 = 2`   |   
| `params.ftp300 = 1`  | `params.ftp300 = 2`      |   
|  `params.str_wsc = 0.35`      |   `params.str_wsc = 0.8` |                                     
|       `params.acc100 = 0.8`                                   |  `params.acc100 = 1.0`                       |
|     `params.acc200 = 0.9`                     |                      `params.acc200 = 1.0`           |
| `params.acc300 = 1` | `params.acc300 = 1` |
|      `params.atk100 = 1`                   |       `params.atk100 = 1.175`                       |
|  `params.atk200 = 1`  |  `params.atk200 = 1.175`  |
|  `params.atk300 = 1`  | `params.atk300 = 1.175`

</details>
<details><summary> Tachi: Shoha </summary>

* Adjusted STR mod.
* Merits into strength attribute modify this weaponskill. Up to ten upgraded levels of strength. 

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.str_wsc = 0.17`   | `params.str_wsc = 0.0 + (player:getMerit(xi.merit.STR) * 0.11)` | 

</details>

### Great Sword
<details><summary> Resolution </summary>

* Raised FTP Mod.
* Raised ATK Mod.
* Raised STR Mod.

| Old       | New          | 
| ------------- |:-------------:| 
| `FTP100: 0.7` | `FTP100: 0.8` |
| `FTP200: 0.8` | `FTP200: 0.9` | 
| `FTP300: 0.9` | `FTP300: 1.0` | 
| `ATK100: 0.85` | `ATK100: 1.1` | 
| `ATK200: 0.85` | `ATK200: 1.1` | 
| `ATK300: 0.85` | `ATK300: 1.1` |
| `STR Modifier: 0.5` | `STR Modifier: 0.85` | 


</details>
<details><summary> Scourge </summary>

* Can Critical Hit

| Old       | New          | 
| ------------- |:-------------:|
| `Can Crit: False` | `Can Crit: True` |
| `CRIT100: 0.0` | `CRIT100: 1.0` |
| `CRIT200: 0.0` | `CRIT200: 1.0` |
| `CRIT300: 0.0` | `CRIT300: 1.0` |


</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>

### Hand to Hand
<details><summary> Ascetics Fury </summary>

* Raised FTP mod.
* Raised STR mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 1`   | `params.ftp100 = 2` | 
|  `params.ftp200 = 1`  | `params.ftp200 = 2`   |   
| `params.ftp300 = 1`  | `params.ftp300 = 2`      |   
|  `params.str_wsc = 0.50`      |   `params.str_wsc = 0.75` |  
| `params.vit_wsc = 0.50` | `params.vit_wsc = 0.75` |                                   
|      `params.atk100 = 1`                   |       `params.atk100 = 2.6`                       |
|  `params.atk200 = 1`  |  `params.atk200 = 2.6`  |
|  `params.atk300 = 1`  | `params.atk300 = 2.6`
</details>
<details><summary> Final Heaven </summary>

* Raised VIT mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.vit_wsc = 0.6`      |   `params.vit_wsc = 1.2` |                                     
|      `params.atk100 = 1`                   |       `params.atk100 = 2`                       |
|  `params.atk200 = 1`  |  `params.atk200 = 2`  |
|  `params.atk300 = 1`  | `params.atk300 = 2`
</details>
<details><summary> Shijin Spiral </summary>

* Raised FTP mod.
* Raised DEX mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 1.0625`   | `params.ftp100 = 1.5` | 
|  `params.ftp200 = 1.0625`  | `params.ftp200 = 1.5`   |   
| `params.ftp300 = 1.0625`  | `params.ftp300 = 1.5`      |   
|  `params.dex_wsc = 0.17`      |   `params.dex_wsc = 0.85` |                                     
|      `params.atk100 = 1.05`                   |       `params.atk100 = 1.2`                       |
|  `params.atk200 = 1.05`  |  `params.atk200 = 1.2`  |
|  `params.atk300 = 1.05`  | `params.atk300 = 1.2`
</details>
<details><summary> Stringing Pummel </summary>

* Raised FTP mod.
* Raised CRIT mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = .75`   | `params.ftp100 = 1.5` | 
|  `params.ftp200 = .75`  | `params.ftp200 = 1.5`   |   
| `params.ftp300 = .75`  | `params.ftp300 = 1.5`      |   
|  `params.crit100 = 0.15`      |   `params.crit100 = 0.35` |  
| `params.crit200 = 0.30` | `params.crit200 = 0.35` |   
| `params.crit300 = 0.45` | `params.crit300 = 0.35` |                                
|      `params.atk100 = 1`                   |       `params.atk100 = 1.1`                       |
|  `params.atk200 = 1`  |  `params.atk200 = 1.1`  |
|  `params.atk300 = 1`  | `params.atk300 = 1.1`
</details>

### Katana
<details><summary> Blade: Jin </summary>

* Raised STR mod.
* Raised DEX mod.
* Raised CRIT mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.str_wsc = 0.3`   | `params.str_wsc = 0.4` | 
|  `params.dex_wsc = 0.3`  | `params.dex_wsc = 0.4`   |   
| `params.crit100 = 0.1`  | `params.crit100 = 0.15`      |   

</details>
<details><summary> Blade: Kamu </summary>

* Raised STR mod.
* Raised INT mod.
* Raised ATK mod.


| Old       | New          | 
| ------------- |:-------------:| 
|  `params.str_wsc = 0.5`   | `params.str_wsc = 0.6` | 
|  `params.int_wsc = 0.5`  | `params.int_wsc = 0.6`   |   
| `params.atk100 = 1.3`  | `params.atk100 = 1.75`      |   
|  `params.atk200 = 1.3`      |   `params.atk200 = 1.75` |                                     
|       `params.atk300 = 1.3`                                   |  `params.atk300 = 1.75`                       |

</details>
<details><summary> Blade: Metsu </summary>

* Raised DEX mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.dex_wsc = 0.6`   | `params.dex_wsc = 0.8` | 
|  `params.atk100 = 1`  | `params.atk100 = 1.25`   |   
| `params.atk200 = 1`  | `params.atk200 = 1.25`      |   
|  `params.atk300 = 1`      |   `params.atk300 = 1.25` |                                     

</details>
<details><summary> Blade: Shun </summary>

* Raised DEX mod.
* Merits into dexterity attribute modify this weaponskill. Up to ten upgraded levels of dexterity. 

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.dex_wsc = player:getMerit(xi.merit.BLADE_SHUN) * 0.17`   | `params.dex_wsc = player:getMerit(xi.merit.DEX) * 0.1` | 

</details>
<details><summary> Blade: Ten </summary>

* Raised FTP mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 2.5` | `params.ftp100 = 3.5` | 
|  `params.ftp200 = 2.75`| `params.ftp100 = 9.5` | 
|  `params.ftp300 = 3` | `params.ftp100 = 12.5`  | 

> 11/27/2022 Revision:

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 2.5` | `params.ftp100 = 3.5` | 
|  `params.ftp200 = 2.75`| `params.ftp100 = 3.7` | 
|  `params.ftp300 = 3` | `params.ftp100 = 4.0` | 
  
</details>


### Marksmanship
<details><summary> Last Stand </summary>

* Raised FTP Mod.
* Raised AGI Mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `FTP100: 2.0`        | `FTP100: 2.7 `| 
|  `FTP200: 2.125`      | `FTP200: 2.8` |   
|  `FTP300: 2.25`       | `FTP300: 3.0` |   
|  `AGI Modifier: 0.00` | `AGI Modifier: 0.98` |                                     


</details>
<details><summary> Detonator </summary>

* Raised FTP Mod.
* Raised AGI Mod.


| Old       | New          | 
| ------------- |:-------------:| 
| `FTP100: 1.5`       | `FTP100: 2.0`| 
| `FTP200: 2.0`       | `FTP200: 2.75`|   
| `FTP300: 2.5`       | `FTP300: 3.0` |   
| `AGI Modifier: 0.3` |  `AGI Modifier: 0.7` |                                     

</details>
<details><summary> Coronach </summary>

* Raised AGI Mod.
* Raised DEX Mod.

| Old       | New          | 
| ------------- |:-------------:| 
| `AGI Modifier: 0.4` | `AGI Modifier: 0.6` |
| `DEX Modifier: 0.4` | `DEX Modifier: 0.6` |

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>

### Polearm
<details><summary> Geirskogul </summary>

* Adjust FTP mods.
* AGI mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 3`   | `params.ftp100 = 2.8` | 
|  `params.ftp200 = 3`  | `params.ftp200 = 2.8`   |   
| `params.ftp300 = 3`  | `params.ftp300 = 2.8`      |   
| `params.agi_wsc = 0.6` | `params.agi_wsc = 0.6` |

</details>
<details><summary> Skewer </summary>

* Adjust ATK mod. 

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.atk100 = 1`   | `params.atk100 = 0.8` | 
|  `params.atk200 = 1`  | `params.atk200 = 0.8`   |   
| `params.atk300 = 1`  | `params.atk300 = 0.8`      |   

</details>
<details><summary> Stardiver </summary>

* Adjust STR formula.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.str_wsc = player:getMerit(xi.merit.STARDIVER) * 0.17`   | `params.str_wsc = player:getMerit(xi.merit.POLEARM) * 0.040` | 

</details>

### Scythe
<details><summary> Entropy </summary>

* Raised FTP Mod.
* Raised INT Mod.
* Raised ATK Mod.

| Old       | New          | 
| ------------- |:-------------:| 
| `FTP100: 0.5`  | `FTP100: 1.2` | 
| `FTP200: 0.5`  | `FTP200: 1.4` |   
| `FTP300: 0.5`  | `FTP300: 1.5` |   
| `INT Modifier: 0.4` | `INT Modifier: 0.85` |                                     
| `ATK100: 1.0` | `ATK100: 1.3` |
| `ATK200: 1.0` | `ATK200: 1.4` |
| `ATK300: 1.0` | `ATK300: 1.5` |

</details>
<details><summary> Catastrophe </summary>

* Raised INT Mod.
* Raised STR Mod.
* Raised Atk Mod.
* Can Critical Hit.

| Old       | New          | 
| ------------- |:-------------:| 
| `INT Modifier: 0.4` | `INT Modifier: 0.5` | 
| `STR Modifier: 0.4` | `STR Modifier: 0.5` |   
| `ATK100: 1.0` | `ATK100: 1.1` |   
| `ATK200: 1.0` | `ATK200: 1.1` |                                     
| `ATK300: 1.0` | `ATK300: 1.1` |
| `Can Critical Hit: False` | `Can Critical Hit: True` |
| `CRIT100: 0.0 ` | `CRIT100: 1.0`  |
| `CRIT200: 0.0`  | `CRIT200: 1.0`  |
| `CRIT300: 0.0`  | `CRIT300: 1.0`  |

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>

### Staff
<details><summary>Garland of Bliss  </summary>

* Raised FTP mod.
* Raised STR mod.
* Raised MND mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 2`   | `params.ftp100 = 3.75` | 
|  `params.ftp200 = 2`  | `params.ftp200 = 3.75`   |   
| `params.ftp300 = 2` | `params.ftp300 = 3.75` |
|  `params.str_wsc = 0.0`      |   `params.str_wsc = 0.6` | 
| `params.mnd_wsc = 0.4` | `params.mnd_wsc = 1.2`                                 

</details>
<details><summary> Gate of Tartarus </summary>

* Raised FTP mod.
* Raised INT mod.
* Raised ATK mod.
* CHR mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 3`   | `params.ftp100 = 3.2` | 
|  `params.ftp200 = 3`  | `params.ftp200 = 3.2`   |   
| `params.ftp300 = 3` | `params.ftp300 = 3.2` |
|  `params.int_wsc = 0.0`      |   `params.int_wsc = 1.3` |    
| `params.chr_wsc = 0.6` | `params.chr_wsc = 0.6` |                               
|      `params.atk100 = 1`                   |       `params.atk100 = 1.5`                       |
|  `params.atk200 = 1`  |  `params.atk200 = 1.5`  |
|  `params.atk300 = 1`  | `params.atk300 = 1.5`
</details>
<details><summary>Omniscience  </summary>

* Raised FTP mod.
* Raised MND mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 2`   | `params.ftp100 = 3.4` | 
|  `params.ftp200 = 2`  | `params.ftp200 = 3.4`   |   
| `params.ftp300 = 2` | `params.ftp300 = 3.4` |
| `params.mnd_wsc = 0.3` | `params.mnd_wsc = 1.3`                                  
</details>
<details><summary>Retribution  </summary>

* Raised FTP mod.
* Raised MND mod.
* Raised STR mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 2`   | `params.ftp100 = 3` | 
|  `params.ftp200 = 2.5`  | `params.ftp200 = 3`   |   
| `params.ftp300 = 3` | `params.ftp300 = 3` |
|  `params.mnd_wsc = 0.5`      |   `params.mnd_wsc = 1` |  
| `params.str_wsc = 0.3` | `params.str_wsc = 0.8` |                                   
|      `params.atk100 = 1`                   |       `params.atk100 = 1.5`                       |
|  `params.atk200 = 1`  |  `params.atk200 = 1.5`  |
|  `params.atk300 = 1`  | `params.atk300 = 1.5`
</details>
<details><summary> Shattersoul </summary>

* Raised number of hits by one.
* Raised FTP mod.
* Raised INT mod.
* Raised ATK mod.

| Old       | New          | 
| ------------- |:-------------:| 
| `params.numHits = 3` | `params.numHits = 4` |
|  `params.ftp100 = 1.375`   | `params.ftp100 = 2` | 
|  `params.ftp200 = 1.375`  | `params.ftp200 = 2`   |   
| `params.ftp300 = 1.375` | `params.ftp300 = 2` |
|  `params.int_wsc = 0.17`      |   `params.int_wsc = 1.2` |                                   
|      `params.atk100 = 1`                   |       `params.atk100 = 1.5`                       |
|  `params.atk200 = 1`  |  `params.atk200 = 1.5`  |
|  `params.atk300 = 1`  | `params.atk300 = 1.5`
</details>
<details><summary> Vidohunir </summary>

* Raised FTP mod.
* Raised INT mod.

| Old       | New          | 
| ------------- |:-------------:| 
|  `params.ftp100 = 1.75`   | `params.ftp100 = 2.75` | 
|  `params.ftp200 = 1.75`  | `params.ftp200 = 2.75`   |   
| `params.ftp300 = 1.75` | `params.ftp300 = 2.75` |
|  `params.int_wsc = 0.3`      |   `params.int_wsc = 1` |                                  
</details>

### Sword
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
<details><summary>  </summary>

* 
* 
* 
* 

| Old       | New          | 
| ------------- |:-------------:| 
|  ` `   | ` ` | 
|  ` `  | ` `   |   
| ` `  | ` `      |   
|  ` `      |   ` ` |                                     
|       ` `                                   |  ` `                       |
|     ` `                     |                      ` `           |
|      ` `                   |       ` `                       |
|  ` `  |  ` `  |
|  ` `  | ` `

</details>
