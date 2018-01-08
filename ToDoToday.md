# Que faisons-nous aujourd'hui


- Quel est votre niveau comparé à la certification ?
  - [C'est quoi ça ?](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/TF%23024)
  - [Unity Certification](https://docs.google.com/spreadsheets/d/1TI_-X7T4Dh67LKkINNmpfvuofxn3RCUhHVNInaRRUsw/edit#gid=0)([Objectif](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/blob/master/WebRef/Document/Unity_Certified_Developer_2017_01_01.pdf)) ?
  - [Gameplayer Programmeur](https://docs.google.com/spreadsheets/d/1TI_-X7T4Dh67LKkINNmpfvuofxn3RCUhHVNInaRRUsw/edit#gid=1179261967)([Objectif](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/blob/master/WebRef/Document/Unity_Certified_Expert_Gameplay_Programmer_2017_09_18.pdf)) ?

Savoir importé les assets des artistes
  - ~~Animation des assets~~
  - Ajuster la taille d'un texture
  - Ajuster la taille d'un son
  - Ajuster le level d'un son
  - Ajuster un point de pivot d'un modèle 3D
  - Savoir faire la différence entre UV & Vertex Color
  - Savoir de quoi est composé un objet 3D
  - Créer et manipuler les particules systèmes
  - Importer et utiliser des shader ([Tilt Brush](https://github.com/googlevr/tilt-brush-toolkit/releases) - [Vertex Color](#))
  - Physics Material

Level stream
- Menu -> Level 1 -> Page de chargement -> Level 2
- Chargement progressif des niveaux ([Async](https://docs.unity3d.com/ScriptReference/SceneManagement.SceneManager.LoadSceneAsync.html))




# Day 3
![](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/blob/master/WebRef/Image/RickAndMorty/RickPortal2_5120x2880.jpg?raw=true)
- Vuforia: https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/M%237013
  - Fork Deck AR : https://github.com/JamsCenter/2017_12_29_DeckAR
  - Créer un compte : https://developer.vuforia.com/downloads/sdk
  - Télécharger Vuforia Core Sample: https://www.assetstore.unity3d.com/en/#!/content/99026
  - Ajouter un image tracker
  - Installer le package Vuforia
  - Installer votre database
  - Utiliser Vuforia sample 
  - Créer un jeu 
- C# Révision
  - C'est quoi la différence entre Variable et propriété ?
  - C'est quoi un constructeur ?
  - C'est quoi un enumération ?
  - Cela veut dire quoi encapsuler ?
  - C'est quoi un if (..){} ?
  - C'est quoi la différence entre un constructeur et une méthode ?
  - C'est quoi une class static ?
  - C'est quoi une méthode static ?
  - C'est quoi un délégué ? 
  - C'est quoi l'héritage en C# ?
  - C'est quoi un interface ?
  - C'est quoi une classe abstraite?
  - C'est quoi le mot clé: override, virtual, new ?
  - Comment ont utilise un interface ?
  - C'est quoi la différence entre (GameObject) MaClass et MaClass as (GamObject)?
  - C'est quoi la surcharge des opérateurs ?
  - Pourquoi c'est un problème si ma classe s'appelle public class éloignée {} ?
  - C'est quoi un if (..){} ? 
  - La différence entre while / for / foreach ?
  - C'est quoi la différence entre une liste et un tableau ?
  - C'est quoi un Destructeur ?
  - C'est quoi un garbedge collector ?
  - C'est quoi un namespace {} ?
  - C'est quoi un les Preprocessors : #if #elseif #endif
  - Comment écrire un Fichier ?
  - C'est quoi une class Générique public class MaClass<A>{} ?


Les Good to know
 - C'est quoi.. 
  - string.format ?
  - DataTime ?
  - Equal / ToString / == operator ?
  - C'est quoi un opérateur ? [M](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/)
  - C'est quoi la surcharge d'un opérateur ? [M](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/overloadable-operators)
  - Exception vs assertion ?
  - C'est quoi la différence entre structure et class ?
  - C'est quoi un constructeur static ?

Les must know later
 - C'est quoi Linq ?
 - c'est quoi le [Regex](https://www.tutorialspoint.com/csharp/csharp_regular_expressions.htm) ?

Les trucs dans Unity
- C'est quoi ?
  - Pourquoi on initialize pas les constructeurs avec Unity ?
  - C'est quoi la différence entre un Thread et les Coroutines ?

# Day 2
## Objectif:
- Définir une idée de jeu très simple
- Programmer en équipe de trois le Gameplay sous Android
- Publier l'application sur le store

## Team
- [Git](https://github.com/SlimRyGy/ReignsLike) - [App](https://play.google.com/apps/testing/be.First.OverReign): Rémy, Tristan, Jérome
- [Git](https://github.com/Sta-ces/Pac-Man) - [App](#): Cédric, François J, Diego
- [Git](#) - [App](https://play.google.com/apps/testing/be.unborn.rollingball): François M, Oliver, Valery
- [Git](#) - [App](#): Neil, Corentin


# Day 1
## Objectif:
- ~~Installer et configurer Android~~ [M](https://docs.unity3d.com/540/Documentation/Manual/android-sdksetup.html)
- Hello Android pour Unity 
- Android connected profiler [M](https://docs.unity3d.com/540/Documentation/Manual/Profiler.html)
- [Input.touchCount](https://docs.unity3d.com/ScriptReference/Input-touchCount.html) / [Input.touches[..].position](https://docs.unity3d.com/ScriptReference/Input.GetTouch.html) 
- [#if UNITY_ANDROID && !UNITY_EDITOR ... #else ... #endif](https://docs.unity3d.com/Manual/PlatformDependentCompilation.html)
- [Input.acceleration](https://docs.unity3d.com/ScriptReference/Input-acceleration.html) / [Input.gyro](https://docs.unity3d.com/ScriptReference/Input-gyro.html)
- [Input.gyro.enabled](https://docs.unity3d.com/ScriptReference/Input-gyro.html) / [Input.compass.enabled](https://docs.unity3d.com/ScriptReference/Compass-enabled.html)
- [Input.location.lastData.latitude](https://docs.unity3d.com/ScriptReference/LocationService.Start.html)

- Unity Remote
- Connected profiler
- Wifi compiling
 

- Créer un compte google développeur [w:blog](https://blog.goodbarber.com/fr/Comment-ouvrir-un-compte-developpeur-Google-Play_a295.html)
- Publier un application sur le store [v:Playlist](https://www.youtube.com/watch?v=4eJ13SpxqeM&list=PLFAQMlaJo92LnmK4ddBgMTKydjmnGyX_d)

### Bonus 
 - [Touch Gestures for Unity](https://assetstore.unity.com/packages/tools/input-management/fingers-touch-gestures-for-unity-41076)
 - [Android Ultimate](https://www.assetstore.unity3d.com/en/#!/content/38872) / [Android Googies](https://assetstore.unity.com/packages/tools/integration/android-native-goodies-pro-67473)

### Parallèle
- Fixer la maîtrise de C#
- Lecture de clean code

------------------------------------    

# Précédemment
- [x] Week #2: [18-21 décembre](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/2017_12_21_ToDoToday): Editer Unity       
- [X] Week #1: [11-15 décembre](https://github.com/JamsCenter/2017_10_16_UnityStarterPack/wiki/2017_12_15_ToDoToday):2D UI /3D Game & Rotation
## 404

- Cherif Weeks ([16 nov - 1 dec]()): Initation au C# via Unity & Initiation à Unity
- Ludo Week ([10 - 13 nov]()): Hello Unity 
- Alex Week ([31 oct-8 nov]()): Les bases du Game Design
