
* the AudioListener of the project is added to the prefab Origin -> CameraHolder
  (sound moves with the player)


## Background Music
* location of mp3 files for music: 
  "Assets/Music"

* is an extra object: BackgroundMusic

* contains the AudioSource

* AudioSource does not contain an AudioClip (set in MusicPlayer c# script)

* PlayOnAwake on; loop off 

    MusicPlayer.cs
    * add all mp3 files to clips array that should be played as background music 
    * clip is selected randomly after the previous clip stopped playing 
      (random order)

* BackroundMusic volume fades if menu is selected 
  (functionality implemented in Update() of RadialMenu.cs)

* BackgroundMusic can be paused/started in game via the menu
  (functionality for buttons of menu regarding to the BackgroundMusic implemented in RadialMenuCanvas -> Interactable ->   Option)

* the BackgroundMusic is deactivated for the clients
  (functionality implemented in .......)

* music links:

    - https://www.youtube.com/watch?v=R4Ztv51x4_Q
    - https://www.youtube.com/watch?v=BbOiqJJ5RxU
    - https://www.youtube.com/watch?v=I3xKltMXJ8w
    - https://www.youtube.com/watch?v=PUL6DDhZViY

## Sounds
(extra AudioSource for sounds)

* if button in menu is pressed
  (functionality implemented in RadialButton.cs)

* if brick of tower selected

* if tower is destroyed
  (functionality implemented in TowerInteractivity.cs)

* location of mp3 files for music and sounds: 
  "Assets/Music/CasualGameSounds"
