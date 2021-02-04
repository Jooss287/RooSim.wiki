## ATK
스테이터스ATK는 상태창에는 그대로 적용되나 실제 공격 시에는 (스테이터스ATK*2)로 적용됩니다.
```
스테이터스ATK = STR + 0.2*(DEX+LUK) + 0.25*BaseLevel
```
스나이퍼가 원거리 공격으로 판단하여 DEX에 따라 데미지가 증가합니다.
```
스테이터스ATK[Sniper] = DEX + 0.2*(STR+LUK) + 0.25*BaseLevel
```
## MATK
```
스테이터스MATK = INT*1.5 + LUK*0.3 + DEX*0.2 + (BaseLevel영향 실험 필요)
```
## DEF
```
스테이터스DEF = BASE*0.5 + VIT*0.5 + AGI*0.2
```
## MDEF

## CRI & CDEF
```
CRI: Luk3당 1 올라가는 크리티컬 확률 수치
CDEF: Luk5당 1 올라가는 크리티컬 확률을 감소시키는 수치
```