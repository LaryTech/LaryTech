---
name: tc-loadlist
description: Genereaza comenzi Total Commander LOADLIST (incarcarea unei liste de fisiere/foldere dintr-un fisier text in panoul stang, drept, activ, tinta sau intr-un tab nou). Foloseste acest skill ori de cate ori utilizatorul cere LOADLIST, LoadList0, "incarca lista in Total Commander", "lista de fisiere in panoul stang/drept", butoane/em_ comenzi in usercmd.ini care afiseaza o lista, sau scripturi PowerShell 5.1 care genereaza o lista si o trimit in Total Commander.
---

# Total Commander - LOADLIST

Sursa: wiki oficial ghisler.ch (paginile din sectiunea "Referinte"). `LOADLIST`: din Total Commander 10.00. `LOADLIST0` si forma `LOADLIST:` din linia de comanda: din 10.52.

## 1. Fapte verificate

| Element | Comportament |
|---|---|
| `LOADLIST <fisier>` | Comanda interna (buton / meniu Start / usercmd.ini). Incarca lista in **panoul activ**. Nu are parametru de panou. |
| `LOADLIST0 <fisier>` | Identic, dar fara mesaje de eroare pentru fisierele inexistente. |
| `LOADLIST:<fisier>` | Forma pentru linia de comanda; se pune in locul unei cai la `/L=`, `/R=`. Echivalent cu `LOADLIST0`. |
| Format lista | Un nume pe linie; numele pot fi intre ghilimele (10.52+); fara wildcard-uri sau expresii regulate. Linie fara cale -> se considera directorul curent. Detaliile fisierelor sunt citite automat. Sunt acceptate si foldere. |

## 2. Alegerea panoului (parametri linie de comanda)

| Parametru | Efect |
|---|---|
| `/O` | Foloseste instanta deja pornita (obligatoriu cand TC ruleaza deja). |
| `/L=` | Panoul **stang**. |
| `/R=` | Panoul **drept**. |
| `/S` | Interpreteaza `/L=` ca **sursa** (panoul activ) si `/R=` ca **tinta** (panoul inactiv). |
| `/T` | Deschide in **tab nou**. |
| `/P=L` / `/P=R` | Panoul activ la pornirea programului. |

Matrice:

| Destinatie | Parametri |
|---|---|
| Stanga | `/O /L=LOADLIST:<lista>` |
| Dreapta | `/O /R=LOADLIST:<lista>` |
| Panoul activ (sursa) | `/O /S /L=LOADLIST:<lista>` |
| Panoul inactiv (tinta) | `/O /S /R=LOADLIST:<lista>` |
| Tab nou, dreapta | `/O /T /R=LOADLIST:<lista>` |

## 3. Exemple usercmd.ini

```ini
[em_LoadListLeft]
cmd=%COMMANDER_EXE%
param=/O /L="LOADLIST:%COMMANDER_PATH%\Liste\lista.txt"
menu=LoadList in panoul stang

[em_LoadListRight]
cmd=%COMMANDER_EXE%
param=/O /R="LOADLIST:%COMMANDER_PATH%\Liste\lista.txt"
menu=LoadList in panoul drept

[em_LoadListTarget]
cmd=%COMMANDER_EXE%
param=/O /S /R="LOADLIST:%COMMANDER_PATH%\Liste\lista.txt"
menu=LoadList in panoul tinta

[em_LoadListRightNewTab]
cmd=%COMMANDER_EXE%
param=/O /T /R="LOADLIST:%COMMANDER_PATH%\Liste\lista.txt"
menu=LoadList in tab nou, panoul drept

[em_LoadListActive]
cmd=LOADLIST
param="%COMMANDER_PATH%\Liste\lista.txt"
menu=LoadList in panoul activ
```

Buton in bara (echivalent `em_LoadListActive`): Command = `LOADLIST`, Parameters = `"C:\Liste\lista.txt"`.

## 4. Exemple PowerShell 5.1

Reguli: PS 5.1, zero diacritice, `Join-Path`, `Start-Process` cu sir de argumente explicit (controleaza exact ghilimelele; `&` din PS 5.1 poate reformula ghilimelele).

### 4.1 Functie reutilizabila

```powershell
function Send-TcLoadList {
    <#
    .SYNOPSIS
        Trimite o lista de cai in Total Commander prin LOADLIST.
    .PARAMETER Path
        Caile (fisiere/foldere) de incarcat.
    .PARAMETER Panel
        Left, Right, Source, Target.
    .PARAMETER NewTab
        Deschide lista intr-un tab nou.
    .PARAMETER TcExe
        Calea catre TOTALCMD64.EXE / TOTALCMD.EXE.
    #>
    [CmdletBinding()]
    param(
        [Parameter(Mandatory = $true, ValueFromPipeline = $true)]
        [string[]] $Path,

        [ValidateSet('Left', 'Right', 'Source', 'Target')]
        [string] $Panel = 'Right',

        [switch] $NewTab,

        [string] $TcExe = 'C:\totalcmd\TOTALCMD64.EXE'
    )
    begin {
        $items = New-Object -TypeName 'System.Collections.Generic.List[string]'
    }
    process {
        foreach ($p in $Path) { $items.Add($p) }
    }
    end {
        if ($items.Count -eq 0) {
            Write-Warning 'Lista este goala; nimic de trimis.'
            return
        }
        if (-not (Test-Path -LiteralPath $TcExe)) {
            throw ('Total Commander nu a fost gasit: {0}' -f $TcExe)
        }

        $listFile = Join-Path -Path $env:TEMP -ChildPath ('tc_loadlist_{0}.txt' -f [guid]::NewGuid().ToString('N'))
        # UTF-8 cu BOM (PS 5.1); cu code page multi-byte este necesar TC 11.50+
        Set-Content -LiteralPath $listFile -Value $items -Encoding UTF8

        switch ($Panel) {
            'Left'   { $sw = '/L=' }
            'Right'  { $sw = '/R=' }
            'Source' { $sw = '/S /L=' }
            'Target' { $sw = '/S /R=' }
        }
        $tab = if ($NewTab) { '/T ' } else { '' }
        $argLine = '/O {0}{1}"LOADLIST:{2}"' -f $tab, $sw, $listFile

        Write-Verbose ('{0} {1}' -f $TcExe, $argLine)
        Start-Process -FilePath $TcExe -ArgumentList $argLine
    }
}
```

### 4.2 Utilizare

```powershell
# Toate scripturile .ps1 modificate azi -> panoul stang
Get-ChildItem -Path 'D:\Proiecte' -Recurse -Filter '*.ps1' |
    Where-Object { $_.LastWriteTime -ge (Get-Date).Date } |
    Select-Object -ExpandProperty FullName |
    Send-TcLoadList -Panel Left

# Fisiere mari (> 100 MB) -> panoul tinta, tab nou
Get-ChildItem -Path 'C:\Users' -Recurse -File -ErrorAction SilentlyContinue |
    Where-Object { $_.Length -gt 100MB } |
    Select-Object -ExpandProperty FullName |
    Send-TcLoadList -Panel Target -NewTab
```

## 5. Capcane

1. **Fara `/O`** se deschide o instanta noua (daca setarile permit mai multe ferestre).
2. **`LOADLIST` din buton nu alege panoul** - pentru stanga/dreapta se foloseste exclusiv linia de comanda (`/L=`, `/R=`).
3. **Ghilimele**: documentatia arata `LOADLIST:path\listfile.txt` fara ghilimele. Forma `/L="LOADLIST:..."` este o presupunere pentru cai cu spatii - neverificata. Daca nu functioneaza, foloseste o cale fara spatii si fara ghilimele.
4. **Codare**: foloseste UTF-8 (`-Encoding UTF8`). Pana la 11.50 (fix 18.12.24), listele UTF-8 nu functionau mereu cand code page-ul curent era multi-byte (ex. chineza). Documentatia nu mentioneaza UTF-16.
5. **Foldere**: inainte de 10.50, folderele fara `\` final nu erau gasite in anumite cazuri (fix 13.10.21). Pe versiuni vechi, termina caile de foldere cu `\`.
6. **Fisierul lista nu trebuie sters imediat** (masura de precautie, nedocumentata): `Start-Process` nu asteapta ca TC sa termine citirea; nu sterge fisierul imediat dupa apel.
7. **Atribut "compressed"**: fisierele comprimate NTFS nu erau incarcate inainte de 11.55.

## 6. Referinte

- https://www.ghisler.ch/wiki/index.php?title=Command_line_parameters
- https://www.ghisler.ch/wiki/index.php?title=List_of_internal_commands
- https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_9.51_-_10.00)
- https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_10.00_-_10.50)
- https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_11.03_-_11.50)
- https://www.ghisler.ch/wiki/index.php?search=LOADLIST&fulltext=1
- Forum: https://www.ghisler.ch/board/search.php?keywords=LOADLIST&terms=all&sr=topics
