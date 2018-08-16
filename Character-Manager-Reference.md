This class registers a game loop action to refresh characters from the server, and updates each character on receipt of the refreshed data. This class uses the global `EventBus` to receive API data asynchronously. `EventBus` handlers are specified with the `@Subscribe` annotation.

## Fields
#### `private final String TAG`
Used for logging.

#### `private PacMacroClient mApiClient`
The API client, passed in through the constructor.

#### `private List<Character> mCharacterList`
The list of characters.

#### `private InitializeMarkerCallback mMapCallback`
The callback used to create new character markers on a map (when a character is received that didn't previously exist).

#### `private CharacterDisplayCriteria mDisplayCriteria`
The criteria for defining visibility of a character (based on the team of the current user).

## Methods
#### `CharacterManager(PacMacroClient apiClient, InitializeMarkerCallback callback, GameController gameController, CharacterDisplayCriteria displayCriteria)`
Constructor. The `apiClient` provides access to making API calls, `callback` is a callback passed in by the calling code allowing the caller to initialize a marker (for example, letting the `SpectatorActivity` initialize character markers on its map), `gameController` holds the game loop, and `displayCriteria` defines which characters should be displayed.

#### `CharacterManager(PacMacroClient apiClient, GameController gameController, CharacterDisplayCriteria displayCriteria)`
Constructor. Defines an empty `InitializeMarkerCallback` and calls the previous constructor.

#### `void onCharacterSent(CharacterSentEvent event)`
An `EventBus` handler for API events when characters are added to the game by the local client.

#### `void onCharactersReceived(CharactersReceivedEvent event)`
An `EventBus` handler for API events when new character data is received. Creates/updates each character's location, state, and visibility. When a character is created for the first time, `InitializeMarkerCallback callback` is used to create the character on the map.

#### `Character getCharacterByType(Character.CharacterType type)`
A convenience method for searching through `mCharacterList` to find the specified character. There can only be one of each character, so this method returns a deterministic and unique result.

#### `Character[] getCharacters()`
A convenience method for converting `mCharacterList` to a `Character[]`.