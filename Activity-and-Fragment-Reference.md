## `LobbyActivity`
The main activity for the app, it holds a `PlayerFragment` and `SpectatorFragment` to allow the user to join a game as either a player or spectator. The `CreditsActivity` is also accessible via the overflow menu.

## `PlayerFragment`
This fragment shows the character selection interface. Selecting a character launches `PlayerActivity`.

## `SpectatorFragment`
This fragment shows the team selection interface. Selecting a team launches `SpectatorActivity`.

## `PlayerActivity`
This activity provides an interface for users to tag other players. More importantly, it starts the `PlayerService` which sends the user's current location to the server periodically. See the [[configuration|configuration]] section for details on how to change the update interval.

## `SpectatorActivity`
This activity shows a map with the current characters in the game and pellets that haven't been eaten. Visibility of this information depends on which team the user is on; spectators on the ghost team cannot see Pacman, while Pacman's team can see everyone. The update interval is controller by `GameController`, see the [[configuration|configuration]] page for details on how to change it.

## `CreditsActivity`
This activity shows the credits. A hidden "sudo" mode is available by tapping on the PacMacro icon 10 times, which is explained in the [[other functionality|other-functionality]] section.