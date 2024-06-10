### Instagram 

##### `ACOUNT`

"rammcodes_"

<img width="323" alt="Screenshot 2024-06-10 at 12 27 21" src="https://github.com/Marwaxhello/frameless-website/assets/112861555/c8ee1774-d371-4524-91b9-88e03bf8cc90">


##### `INSPO`


<img width="323" alt="Screenshot 2024-06-10 at 12 27 49" src="https://github.com/Marwaxhello/frameless-website/assets/112861555/db70ce1d-7cdd-43fc-97d3-a7893f37181b">

<img width="323" alt="Screenshot 2024-06-10 at 12 28 19" src="https://github.com/Marwaxhello/frameless-website/assets/112861555/bd640dd9-1ad0-47e0-980d-76ce8941fe24">

Ik heb veel geleerd over CSS grids, animaties en andere geavanceerde technieken, maar helaas kon ik deze kennis niet direct toepassen in mijn code. Dit kwam doordat ik plotseling andere werkplannen kreeg die niets te maken hadden met de lessen die ik had gevolgd. Hoewel het teleurstellend was dat ik mijn nieuwe vaardigheden niet meteen kon gebruiken, ben ik nog steeds dankbaar voor de kennis die ik heb opgedaan en ben ik van plan deze in de toekomst toe te passen wanneer de mogelijkheid zich voordoet.

### Geleerde Commandos

1. `git cherry-pick` is een Git-commando dat wordt gebruikt om specifieke commits van één branch naar een andere te kopiëren. Het kan handig zijn wanneer je slechts enkele specifieke wijzigingen van een branch wilt overnemen zonder de volledige branch samen te voegen.

```
git cherry-pick <commit-hash>
```

Hierbij vervang je `<commit-hash>` door de hash van de commit die je wilt overnemen. Dit commando zal de wijzigingen van die specifieke commit toepassen op de huidige branch waarop je je bevindt.


Dit zal de wijzigingen van de commit met hash `---` toepassen op de huidige branch.

2. Git-commando `fixup` wordt vaak gebruikt in combinatie met interactieve rebase om eerdere commits te combineren of te corrigeren. Wanneer je een commit wilt maken die de wijzigingen van een eerdere commit corrigeert, kun je `fixup` gebruiken om dit te doen zonder de commitberichten opnieuw te hoeven schrijven.

```
git commit --fixup <commit-hash>
```

Dit commando maakt een "fixup commit" aan voor de opgegeven commit-hash. Wanneer je later een interactieve rebase uitvoert en je commits samenvoegt, zullen de fixup commits worden samengevoegd met hun doelcommit, waardoor de wijzigingen van de fixup commit worden toegepast op de doelcommit. Dit helpt bij het schoon houden van de commitgeschiedenis door onnodige commits te verminderen.