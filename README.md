# 👻 Modúl Slándála Ghost
**Uirlis Daingnithe Slándála Windows & Azure Bunaithe ar PowerShell**

> **Daingniú slándála réamhghníomhach do phointí deiridh Windows agus timpeallachtaí Azure.** Soláthraíonn Ghost feidhmeanna daingnithe bunaithe ar PowerShell a d'fhéadfadh cabhrú le veicteoirí ionsaithe coitianta a laghdú trí sheirbhísí agus prótacail nach gá a dhíchumasú.

## ⚠️ Séanadh Tábhachtach

**TÁSTÁIL RIACHTANACH**: Déan tástáil ar Ghost i dtimpeallachtaí neamh-táirgthe i gcónaí ar dtús. D'fhéadfadh tionchar a bheith ag díchumasú seirbhísí ar fheidhmeanna gnó dlisteanacha.

**NÍL AON RÁTHAÍOCHTAÍ ANN**: Cé go ndíríonn Ghost ar veicteoirí ionsaithe coitianta, ní féidir le haon uirlis slándála gach ionsaí a chosc. Is comhpháirt amháin é seo de straitéis chuimsitheach slándála.

**TIONCHAR OIBRIÚCHÁIN**: D'fhéadfadh tionchar a bheith ag roinnt feidhmeanna ar fheidhmiúlacht an chórais. Déan athbhreithniú cúramach ar gach socrú roimh imscaradh.

**MEASÚNÚ GAIRMIÚIL**: Do thimpeallachtaí táirgthe, déan comhairliúchán le saineolaithe slándála lena chinntiú go n-ailíníonn socruithe le riachtanais d'eagraíochta.

## 📊 An Tírdhreach Slándála

Shroich damáiste ransomware **$57 billiún in 2025**, le taighde a léiríonn go mbaineann go leor ionsaithe rathúla leas as seirbhísí bunúsacha Windows agus míchumraíochtaí. Áirítear le veicteoirí ionsaithe coitianta:

- **Baineann 90% d'eachtraí ransomware** le saothrú RDP
- **Chuir leochaileachtaí SMBv1** ar chumas ionsaithe cosúil le WannaCry agus NotPetya
- **Is í macraí cáipéise** an príomhmhodh seachadta malware fós
- **Leanann ionsaithe bunaithe ar USB** ag díriú ar líonraí aer-bhearnaithe
- **Tá mí-úsáid PowerShell** tar éis méadú go suntasach le blianta beaga anuas

## 🛡️ Feidhmeanna Slándála Ghost

Soláthraíonn Ghost **16 fheidhm daingnithe Windows** móide **comhtháthú slándála Azure**:

### Daingniú Pointe Deiridh Windows

| Feidhm | Cuspóir | Cúinsí |
|----------|---------|----------------|
| `Set-RDP` | Bainistíonn rochtain Deasc Chianda | D'fhéadfadh tionchar a bheith aige ar riarachán cianda |
| `Set-SMBv1` | Rialaíonn prótacal SMB oidhreachta | Riachtanach do chórais an-sean |
| `Set-AutoRun` | Rialaíonn AutoPlay/AutoRun | D'fhéadfadh tionchar a bheith aige ar chaoithiúlacht úsáideora |
| `Set-USBStorage` | Srianta ar ghléasanna stórála USB | D'fhéadfadh tionchar a bheith aige ar úsáid dhlisteanach USB |
| `Set-Macros` | Rialaíonn forghníomhú macraí Office | D'fhéadfadh tionchar a bheith aige ar cháipéisí macra-chumasaithe |
| `Set-PSRemoting` | Bainistíonn PowerShell cianda | D'fhéadfadh tionchar a bheith aige ar bhainistíocht chianda |
| `Set-WinRM` | Rialaíonn Windows Remote Management | D'fhéadfadh tionchar a bheith aige ar riarachán cianda |
| `Set-LLMNR` | Bainistíonn prótacal réitigh ainmneacha | De ghnáth sábháilte a dhíchumasú |
| `Set-NetBIOS` | Rialaíonn NetBIOS thar TCP/IP | D'fhéadfadh tionchar a bheith aige ar fheidhmchláir oidhreachta |
| `Set-AdminShares` | Bainistíonn comhroinntí riaracháin | D'fhéadfadh tionchar a bheith aige ar rochtain comhad cianda |
| `Set-Telemetry` | Rialaíonn bailiú sonraí | D'fhéadfadh tionchar a bheith aige ar chumais dhiagnóiseacha |
| `Set-GuestAccount` | Bainistíonn cuntas Aoi | De ghnáth sábháilte a dhíchumasú |
| `Set-ICMP` | Rialaíonn freagraí ping | D'fhéadfadh tionchar a bheith aige ar dhiagnóisic líonra |
| `Set-RemoteAssistance` | Bainistíonn Cúnamh Cianda | D'fhéadfadh tionchar a bheith aige ar oibríochtaí deisce cabhrach |
| `Set-NetworkDiscovery` | Rialaíonn aimsiú líonra | D'fhéadfadh tionchar a bheith aige ar bhrabhsáil líonra |
| `Set-Firewall` | Bainistíonn Balla Dóiteáin Windows | Ríthábhachtach do shlándáil líonra |

### Slándáil Scamall Azure

| Feidhm | Cuspóir | Riachtanais |
|----------|---------|--------------|
| `Set-AzureSecurityDefaults` | Cumasaíonn bunslándáil Azure AD | Ceadanna Microsoft Graph |
| `Set-AzureConditionalAccess` | Cumraíonn beartais rochtana | Ceadúnú Azure AD P1/P2 |
| `Set-AzurePrivilegedUsers` | Iniúchann cuntais phribhléideacha | Ceadanna Riaradóra Uilíoch |

### Roghanna Imscartha Fiontair

| Modh | Cás Úsáide | Riachtanais |
|--------|----------|--------------|
| **Forghníomhú Díreach** | Tástáil, timpeallachtaí beaga | Cearta riaradóra logánta |
| **Group Policy** | Timpeallachtaí fearainn | Riaradóir fearainn, bainistíocht GP |
| **Microsoft Intune** | Gléasanna bainistíthe scamall | Ceadúnú Intune, Graph API |

## 🚀 Tús Tapa

### Measúnú Slándála
```powershell
# Luchtaigh modúl Ghost
Invoke-WebRequest 'https://raw.githubusercontent.com/jimrtyler/Ghost/main/Ghost.ps1' -OutFile .\Ghost.ps1
Get-Content .\Ghost.ps1
. .\Ghost.ps1

# Seiceáil seasamh slándála reatha
Get-Ghost
```

### Daingniú Bunúsach (Tástáil ar Dtús)
```powershell
# Daingniú riachtanach - tástáil i dtimpeallacht saotharlainne ar dtús
Set-Ghost -SMBv1 -AutoRun -Macros

# Athbhreithnigh athruithe
Get-Ghost
```

### Imscaradh Fiontair
```powershell
# Imscaradh Group Policy (timpeallachtaí fearainn)
Set-Ghost -SMBv1 -AutoRun -GroupPolicy

# Imscaradh Intune (gléasanna bainistíthe scamall)
Set-Ghost -SMBv1 -RDP -USBStorage -Intune
```

## 📋 Modhanna Suiteála

### Rogha 1: Íoslódáil Dhíreach (Tástáil)
```powershell
Invoke-WebRequest 'https://raw.githubusercontent.com/jimrtyler/Ghost/main/Ghost.ps1' -OutFile .\Ghost.ps1
Get-Content .\Ghost.ps1
. .\Ghost.ps1
```

### Rogha 2: Suiteáil Modúil
```powershell
# Suiteáil ó PowerShell Gallery (nuair atá ar fáil)
Install-Module Ghost -Scope CurrentUser
Import-Module Ghost
```

### Rogha 3: Imscaradh Fiontair
```powershell
# Cóipeáil chuig suíomh líonra d'imscaradh Group Policy
# Cumraigh scripteanna PowerShell Intune d'imscaradh scamall
```

## 💼 Samplaí Cás Úsáide

### Gnó Beag
```powershell
# Cosaint bhunúsach le tionchar íosta
Set-Ghost -SMBv1 -AutoRun -Macros -ICMP
```

### Timpeallacht Sláinte
```powershell
# Daingniú dírithe ar HIPAA
Set-Ghost -SMBv1 -RDP -USBStorage -AdminShares -Telemetry
```

### Seirbhísí Airgeadais
```powershell
# Cumraíocht ardslándála
Set-Ghost -RDP -SMBv1 -AutoRun -USBStorage -Macros -PSRemoting -AdminShares
```

### Eagraíocht Scamall-Chéad
```powershell
# Imscaradh bainistíthe Intune
Connect-IntuneGhost -Interactive
Set-Ghost -SMBv1 -RDP -AutoRun -Macros -Intune
```

## 🔍 Sonraí Feidhme

### Feidhmeanna Lárnach Daingnithe

#### Seirbhísí Líonra
- **RDP**: Blocálann rochtain deasc chianda nó randamaíonn port
- **SMBv1**: Díchumasaíonn prótacal comhroinnte comhad oidhreachta
- **ICMP**: Cuireann cosc ar fhreagraí ping do thaiscéalaíocht
- **LLMNR/NetBIOS**: Blocálann prótacail réitigh ainmneacha oidhreachta

#### Slándáil Feidhmchláir  
- **Macraí**: Díchumasaíonn forghníomhú macraí in fheidhmchláir Office
- **AutoRun**: Cuireann cosc ar fhorghníomhú uathoibríoch ó mheáin inbhainte

#### Bainistíocht Chianda
- **PSRemoting**: Díchumasaíonn seisiúin PowerShell chianda
- **WinRM**: Stopaíonn Windows Remote Management
- **Remote Assistance**: Blocálann ceangail cúnaimh chianda

#### Rialú Rochtana
- **Admin Shares**: Díchumasaíonn comhroinntí C$, ADMIN$
- **Guest Account**: Díchumasaíonn rochtain chuntais Aoi
- **USB Storage**: Srianta ar úsáid gléas USB

### Comhtháthú Azure
```powershell
# Ceangail le tionónta Azure
Connect-AzureGhost -Interactive

# Cumasaigh réamhshocruithe slándála
Set-AzureSecurityDefaults -Enable

# Cumraigh rochtain choinníollach
Set-AzureConditionalAccess -BlockLegacyAuth -RequireMFA

# Iniúch úsáideoirí pribhléideacha
Set-AzurePrivilegedUsers -AuditOnly
```

### Comhtháthú Intune (Nua i v2)
```powershell
# Ceangail le Intune
Connect-IntuneGhost -Interactive

# Imscaradh trí bheartais Intune
Set-IntuneGhost -Settings @{
    RDP = $true
    SMBv1 = $true
    USBStorage = $true
    Macros = $true
}
```

## ⚠️ Cúinsí Tábhachtacha

### Riachtanais Tástála
- **Timpeallacht Saotharlainne**: Tástáil gach socrú i dtimpeallacht scartha ar dtús
- **Imscaradh Céimnithe**: Roll amach de réir a chéile chun fadhbanna a aithint
- **Plean Rollback**: Cinntigh gur féidir leat athruithe a chúlú má tá gá
- **Doiciméadú**: Taifead a dhéanamh ar na socruithe a oibríonn do do thimpeallacht

### Tionchar Féideartha
- **Táirgiúlacht Úsáideora**: D'fhéadfadh tionchar a bheith ag socruithe áirithe ar shreafaí oibre laethúla
- **Feidhmchláir Oidhreachta**: D'fhéadfadh prótacail áirithe a bheith ag teastáil ó chórais níos sine
- **Rochtain Chianda**: Smaoinigh ar thionchar ar riarachán cianda dlisteanach
- **Próisis Ghnó**: Fíoraigh nach mbriseann socruithe feidhmeanna criticiúla

### Teorainneacha Slándála
- **Cosaint i nDoimhneacht**: Is ciseal amháin slándála é Ghost, ní réiteach iomlán
- **Bainistíocht Leanúnach**: Teastaíonn monatóireacht agus nuashonruithe leanúnacha ó shlándáil
- **Oiliúint Úsáideora**: Caithfidh rialtais theicniúla a bheith péireáilte le feasacht slándála
- **Éabhlóid Bagairt**: D'fhéadfadh modhanna ionsaithe nua cosaintí reatha a sheachaint

## 🎯 samplaí Cás Ionsaithe

Cé go ndíríonn Ghost ar veicteoirí ionsaithe coitianta, braitheann cosc sonrach ar chur chun feidhme agus tástáil cheart:

### Ionsaithe Stíl WannaCry
- **Maolú**: `Set-Ghost -SMBv1` díchumasaíonn an prótacal leochaileach
- **Breithniú**: Cinntigh nach bhfuil aon chóras oidhreachta ag teastáil SMBv1

### Ransomware Bunaithe ar RDP
- **Maolú**: `Set-Ghost -RDP` blocálann rochtain deasc chianda
- **Breithniú**: D'fhéadfadh modhanna rochtana chianda malartacha a bheith ag teastáil

### Malware Bunaithe ar Cháipéis
- **Maolú**: `Set-Ghost -Macros` díchumasaíonn forghníomhú macraí
- **Breithniú**: D'fhéadfadh tionchar a bheith aige ar cháipéisí macra-chumasaithe dlisteanacha

### Bagairtí Iompaithe USB
- **Maolú**: `Set-Ghost -USBStorage -AutoRun` srianta ar fheidhmiúlacht USB
- **Breithniú**: D'fhéadfadh tionchar a bheith aige ar úsáid dhlisteanach gléas USB

## 🏢 Gnéithe Fiontair

### Tacaíocht Group Policy
```powershell
# Cuir socruithe i bhfeidhm trí chlár Group Policy
Set-Ghost -SMBv1 -RDP -AutoRun -GroupPolicy

# Baileann socruithe fearann-leathan tar éis athnuachan GP
gpupdate /force
```

### Comhtháthú Microsoft Intune
```powershell
# Cruthaigh beartais Intune do shocruithe Ghost
Set-IntuneGhost -Settings $GhostSettings -Interactive

# Imscarann beartais go gléasanna bainistíthe go huathoibríoch
```

### Tuairisciú Comhlíonta
```powershell
# Gin tuairisc mheasúnaithe slándála
Get-Ghost | Export-Csv -Path "SecurityAudit-$(Get-Date -Format 'yyyy-MM-dd').csv"

# Tuairisc seasaimh slándála Azure
Get-AzureGhost | Out-File "AzureSecurityReport.txt"
```

## 📚 Dea-Chleachtais

### Réamh-Imscaradh
1. **Doiciméadaigh Staid Reatha**: Rith `Get-Ghost` roimh athruithe
2. **Tástáil go Críochnúil**: Bailíochtaigh i dtimpeallacht neamh-táirgthe
3. **Pleanáil Rollback**: Bí ar an eolas conas gach socrú a chúlú
4. **Athbhreithniú Páirtí Leasmhar**: Cinntigh go gceadaíonn aonaid ghnó athruithe

### Le Linn Imscaradh
1. **Cur Chuige Céimnithe**: Imscaradh chuig grúpaí píolótacha ar dtús
2. **Monatóir Tionchar**: Féach amach do ghearáin úsáideora nó fadhbanna córais
3. **Doiciméadaigh Fadhbanna**: Taifead aon fhadhbanna do thagairt amach anseo
4. **Cumarsáid Athruithe**: Cuir úsáideoirí ar an eolas faoi fheabhsúcháin slándála

### Iar-Imscaradh
1. **Measúnú Rialta**: Rith `Get-Ghost` go tráthrialta chun socruithe a fhíorú
2. **Nuashonraigh Doiciméadú**: Coinnigh cumraíochtaí slándála cothrom le dáta
3. **Athbhreithnigh Éifeachtacht**: Monatóir do theagmhais shlándála
4. **Feabhsúchán Leanúnach**: Coigeartaigh socruithe bunaithe ar thírdhreach bagairt

## 🔧 Fabhtcheartú

### Fadhbanna Coitianta
- **Earráidí Ceada**: Cinntigh go bhfuil seisiún PowerShell ardaithe
- **Spleáchais Seirbhíse**: D'fhéadfadh spleáchais a bheith ag seirbhísí áirithe
- **Comhoiriúnacht Feidhmchláir**: Tástáil le feidhmchláir ghnó
- **Nascacht Líonra**: Fíoraigh go n-oibríonn rochtain chianda fós

### Roghanna Téarnaimh
```powershell
# Athchumasaigh seirbhísí sonracha má tá gá
Set-RDP -Enable
Set-SMBv1 -Enable
Set-AutoRun -Enable
Set-Macros -Enable
```

## 👨‍💻 Faoin Údar

**Jim Tyler** - Microsoft MVP do PowerShell
- **YouTube**: [@PowerShellEngineer](https://youtube.com/@PowerShellEngineer) (10,000+ síntiúsóir)
- **Nuachtlitir**: [PowerShell.News](https://powershell.news) - Faisnéis shlándála sheachtainiúil
- **Údar**: "PowerShell for Systems Engineers"
- **Taithí**: Deichniúir d'uathoibriú PowerShell agus slándáil Windows

## 📄 Ceadúnas & Séanadh

### Ceadúnas MIT
Soláthraítear Ghost faoi Cheadúnas MIT d'úsáid, modhnú agus dáileadh saor in aisce.

### Séanadh Slándála
- **Gan Bharánta**: Soláthraítear Ghost "mar atá" gan bharánta d'aon chineál
- **Tástáil Riachtanach**: Déan tástáil i dtimpeallachtaí neamh-táirgthe i gcónaí ar dtús
- **Treoir Ghairmiúil**: Déan comhairliúchán le saineolaithe slándála d'imscartha táirgthe
- **Tionchar Oibriúcháin**: Níl na húdair freagrach as aon suaitheadh oibriúcháin
- **Slándáil Chuimsitheach**: Is comhpháirt amháin é Ghost de straitéis iomlán slándála

### Tacaíocht
- **GitHub Issues**: [Tuairiscigh fabhtanna nó iarr gnéithe](https://github.com/jimrtyler/Ghost/issues)
- **Doiciméadú**: Úsáid `Get-Help <function> -Full` do chabhair mhionsonraithe
- **Pobal**: Fóraim phobail PowerShell agus slándála

---

**🔒 Neartaigh do sheasamh slándála le Ghost - ach déan tástáil i gcónaí ar dtús.**

```powershell
# Tosaigh le measúnú, ní le toimhdí
Get-Ghost
```

**⭐ Cuir réalta leis an stór seo má chabhraíonn Ghost le do sheasamh slándála a fheabhsú!**