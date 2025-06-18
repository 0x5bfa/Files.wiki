# Shell verbs

##  Pin to Frequent Command

### CLSID

```
B455F46E-E4AF-4035-B0A4-CF18D2F6F28E
```

### Definition

```C#
public class CPinToFrequentPlacesExecute :
    IObjectWithSelection,
    IExecuteCommand,
    IExplorerCommandState,
    IObjectWithAssociationElement,
    IObjectWithSite,
    IUnknown
{}
```

### Used by

Verb name|Command name (@shell32.dll)
---|---
`*\pintohomefile`|`#51608` `お気に入りに追加(&F)`
`Folder\pintohome`|`#51601` `クイック アクセスにピン留めする(&Q)`
`Network\pintohome`|`#51389` `お気に入りに追加`
`{679f85cb-0220-4080-b29b-5540cc05aab6}\pintohome` (old Home folder)|`#51388` `現在のフォルダーをクイック アクセスにピン留め`
`{f874310e-b6b7-47dc-bc84-b9e6b38f5903}\pintohome` (new Home folder)|`#51388` `現在のフォルダーをクイック アクセスにピン留め`
`Drive\pintohome`|`#51377` `クイック アクセスに​​ピン留めする`

## UnPin From Frequent Command

### CLSID

```
EE20EEBA-DF64-4A4E-B7BB-2D1C6B2DFCC1
```

### Definition

```C#
public CUnPinFromFrequentPlacesExecute :
    IObjectWithSelection,
    IExplorerCommandState,
    IObjectWithAssociationElement,
    IObjectWithSite,
    IUnknown
{}
```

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

