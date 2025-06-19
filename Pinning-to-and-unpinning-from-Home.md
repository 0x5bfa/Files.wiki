# Shell verbs

##  Pin to Frequent Command

### CLSID

```C
// CLSID_PinToFrequentExecute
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

## Pin To Home Command

### CLSID

```C
// CLSID_PinToHomeCommand
70438D09-456A-4A6F-86FE-1C1A3AFC699E
```

### Definition

```C#
public CPinToHomeCommand :
    IExplorerCommand,
    IExplorerCommand2,
    IObjectWithSite,
    IUnknown
{}
```

### Used by

Verb name|Command name (@shell32.dll)
---|---
`Windows.PinToHome` (alias)|`#51601` `クイック アクセスにピン留めする(&Q)`<br/>`#51383` `フォルダーを クイック アクセス にピン留めする`

## UnPin From Frequent Command

### CLSID

```C
// 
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

### Used by

Verb name|Command name (@shell32.dll)
---|---
`PinnedFrequentPlace\unpinfromhome`|`#51605` `クイック アクセスからピン留めを外す(&Q)`

## UnPin From Recent Command

### CLSID

```C
// 
D1BBB611-641B-4B9C-9A7F-030E0CB6845E
```

### Definition

```C#
public UnPinFromRecentExecute :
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
`PinnedRecentDocument\unpinfromhomefile`|`#51603` `お気に入りから削除(&F)`

# References

- https://devblogs.microsoft.com/oldnewthing/20100312-01/?p=14623