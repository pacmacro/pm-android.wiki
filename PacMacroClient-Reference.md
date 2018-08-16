This class is the API client. It uses [`Retrofit`](https://square.github.io/retrofit/) for sending/receiving HTTP requests and [`GSON`](https://github.com/google/gson) for serialization/deserialization of requests/responses. The actual HTTP calls used are defined in [[PacMacroService|pacmacroservice-reference]].

## Fields
#### `private static final String TAG`
Used for logging.

#### `private static final String BASE_URL`
The URL for the API server.

#### `private Retrofit retrofit`
The instantiation of the `Retrofit` builder. The builder is created with the URL of the endpoint and any converters for serialization/deserialization, and is then used to create a service that makes the actual requests.

#### `private PacMacroService service`
The `Retrofit` service that makes HTTP requests/responses to the API. Created by the `retrofit` builder and bound to an interface that defines each API call (in our case, `PacMacroService` is our API interface).

## Methods
#### `addGhost(float latitude, float longitude)`
Adds a ghost at the specified lat/lon location. Responses are posted to the `CharacterSentEvent` on the `EventBus`.

#### `void getCharacters()`
Gets the characters in the game. Responses are posted to the `CharactersReceivedEvent` on the `EventBus`.

#### `void setCharacterLocation(Character.CharacterType characterType, double latitude, double longitude)`
Sets the location of a character to the specified lat/lon location. Responses are not used.

#### `void getPellets()`
Gets the pellets in the game. Responses are posted to the `PelletReceivedEvent` on the `EventBus`

#### `void updateCharacterState(Character.CharacterType characterType, Character.CharacterState characterState)`
Update the state of a character. Responses are posted to the `CharacterStateSentEvent` on the `EventBus`

#### `void selectCharacter(final Character.CharacterType characterType, double latitude, double longitude)`
Select a character (ie. when joining a game). Responses are not used.

#### `void deselectCharacter(final Character.CharacterType characterType)`
Deselect a character (ie. when leaving a game). Responses are not used.
