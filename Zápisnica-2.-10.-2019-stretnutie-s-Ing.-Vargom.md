**Miesto:** Odborárska 21

**Stretnutie s pánom Ing. Vargom**

**Výber a špecifikácia projektu** - Rozpoznávanie žmurkacích gést

Technické špecifikácie
* Open CV, Python
* windows aplikácia, webcamera, nezávyslé od konkrétneho hardvéru

Kamera
* fullscreen živý obraz, zanechávať ratio camery
* kontrola expozície, upozornenie pri nedostatku svetla
* oblasť záujmu kamery (najväčšia tvár / najbližšia ku stredu)
* modulárny program (input sa posiela ďalšej časti)


Gestá
* detekcia žmurkania a jeho dĺžky 
  * bonus: kalibrácia dĺžky žmurkania
  * bonus: pohľad doľava, doprava
* nelimitovať počet gést
* pozor na overlap (gesto nesmie byť prefixom iného gesta / musí byť po geste pauza)
* nápoveda gést
* výpis po rozoznaní gesta
* bonus: UI pre nastavovanie gést

Dokumentácia
* návod na nastavovanie gést
* text ku exponátu, vhodný aj pre deti