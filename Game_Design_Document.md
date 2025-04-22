# Silence & Dungeons 🔇 🐉

## Kurzbeschreibung ️

Projektarbeit aus der Veranstalltung **Entwicklung von Computerspielen** im Sommersemster 2022.  <br> Erstellt von Leonhard Schuster & Stefan Rybinski

## Spielablauf :arrows_counterclockwise:

- Der Spieler spawnt noch ohne Waffe und ohne Fähigkeiten am **Marktplatz**.
- Der **Blacksmith** gibt dem Hero ein **Schwert**.
- Wenn der Spieler versucht zum Sumpf zu kommen, aber er noch nicht mit dem Blacksmith gesprochen hat, wir der Spieler zurückgestoßen und ein Hinweis wird gegeben.
----
- Im **Sumpf** muss der Spieler **alle Monster eleminieren**.
- Sobald der oben gennante Punkt erreicht ist, ...
  - ... kann der Spieler mit dem **Alchemist reden** um die Fähigkeit zu erhalten.
  - ... erhält der Spieler seine **fehlenden Lebenspunkte** zurück
- Der Spieler kann das End-Level betretten, sobald er die neue Fähigkeit erhalten hat.
- Wenn der Sumpf einmal **komplett gecleart** ist, werden die Monster nicht neu gespawnt.
-----
- Im **End** versucht der Spieler den **finalen Boss** zu besiegen. 
- **Jede 15 Sekunden** werden **Skeletons gespawnt** um den Kampf zu erschweren.
- Es können **maximal 4 Skeletons** zeitgleich am Leben sein. 
- Wenn der Spieler den **Paladin besigt, endet das Spiel**. 
-----
- **Stirbt der Spieler** zu irgend einem Zeitpunkt während des Spiels, wird dieser ohne Speicherung des Spielfortschritts am **Anfang respawnt**.  
## Hero 🦸 ⚔️

![img/hero_magic.gif](img/hero_walk.gif)
##### Angriff mit dem Schwert

![img/hero_magic.gif](img/hero_attack.gif)

##### Angriff durch Magie

<img src="./img/hero_magic.gif" width=350>

### Steuerung
| Keys | Action |
|------|--------|
| WASD | Bewegen |
| E | Interagieren |
| Arrows | Schwerangriff |
| Space | Fähigkeit |

## Map :earth_africa:

![Overview](img/map_overview.png)

#### Marktplatz

![Marktplatz](img/map_main.PNG)
1. Spawnpoint
2. Blacksmith
3. Eingang zum Sumpf

#### Sumpf

![Sumpf](img/map_sumpf.PNG)
1. Ausgang zurück zum Marktplatz
2. Alchemist
3. Eingang zum End

#### End

![End](img/map_end.PNG)
1. Ausgang zurück zum Sumpf
## NPCs :princess:
| Name | Standort | Text | Return Item |
|------|----------|------|-------------|
| Blacksmith | Marktplatz, diagonal zum Spawnpoint | *I just finished this sword! Take it, it might come in handy...* | Schwert |
| Alchemist | Sumpf, rechts oben | *Kill all the monsters and I will reward you!*<br> -----<br> *Thanks for the help! Here's some magic...* | Magie |

## Gegner :dragon_face:
| Name | Sprite | Beschreibung | Standort |
|------|--------------------|-------|-----|
| Pumpkin | ![Pumpkin](img/enemie_pumpkin.PNG)| Der Pumpkin verfolgt den Hero solange dieser in seiner Range ist. Sobald der Hero sich aus der Pumpkin Range entfernt hat, schläft der Pumpkin auf der Stelle ein.Seine Angriff ist schnell und im Nahkampf. | Sumpf |
| Giant Toad | ![Toad](img/enemie_toad.PNG)| In seiner inaktiven Form bewegt sich der Giant Toad zwischen 3 Punkten hin und her. Sobald er den Spieler in Reichweit hat, verfolgt er diesen.  Seine Angriffe sind langsam und im Fernkampf. Er schleckt dich ab! | Sumpf |
| Druid | ![Druid](img/enemie_druid.PNG)  | In seiner inaktiven Form bewgt sich der Druid zwischen 2 Punkten hin und her. Sobald der Hero in seiner Angriffsreichweite ist, fängt der Druid an Tentakeln aus dem Boden zu beschwören. | Sumpf |
| Skeleton | ![Skeleton](img/enemie_skeleton.PNG) | Das Skeleton hat basiert auf der Selben Logik wie der Pumpkin. **Besonderheit im End:** Jede 20 Sekunden werden biszu 4 Skeletons gespawnt.| End |
| Paladin | ![Paladin](img/enemie_paladin.PNG) | Der Paladin ist der finale Boss im Spiel. Dieser hat zwei Möglichkeiten den Spieler zu attackieren. Im Nahkampf schwingt er seinen Hammer und verursacht dem Spieler Schaden und starken Knock-Back. Im Fernkampf wirft der Paladin seinen Hammer kontinuierlich. | End |

## User Interface 🎮
#### Health Bar
![HealtBar](img/HealtBar.PNG)

zeigt den aktuellen, aber relativen Stand der HP an. Relativ, da nur 8-stufig.

#### Dialog Box
![DialogBox](img/dialogBox.PNG)

zeigt dem Spieler Hinweise oder NPC Dialoge an. 
> ⚠️ Die Dialog Box muss geschlossen werden, damit sich der Spieler weiter bewegen kann.


## Ästetik :blossom:

Der Stil des Spiels soll PixelArt sein (siehe [Repository](https://inf-git.fh-rosenheim.de/studschule1808/the-monkey-of-isaac/-/tree/main/source/images)). Wir erhoffen die einfache Grafik eine schnelle Erweiterung ermöglicht, falls die vorhanden Assets nicht ausreichen. 

