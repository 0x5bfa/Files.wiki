# Relevant shell verbs

Verb name|CLSID|Impl|Command name (@shell32.dll)
---|---|---|---
`*\pintohomefile`|`B455F46E-E4AF-4035-B0A4-CF18D2F6F28E`|`CPinToFrequentPlacesExecute`|`#51608` `お気に入りに追加(&F)`
`Folder\pintohome`|〃|〃|`#51601` `クイック アクセスにピン留めする(&Q)`
`Network\pintohome`|〃|〃|`#51389` `お気に入りに追加`
---

# CPinToFrequentPlacesExecute

## Definition

```C++
class CPinToFrequentPlacesExecute :
    public IExecuteCommand,
    public IObjectWithSelection,
    ... {}
```

## CLSID

```
B455F46E-E4AF-4035-B0A4-CF18D2F6F28E
```

