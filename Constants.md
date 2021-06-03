`shared/constants.ts`

Contains a set of constants that are used both client-side and server-side.

* Some constants are additionally grouped into categories for additional clarity and better wrapping
* Helps to keep code clean and change in-game stats easily from one file.
* Includes COST, HP, INCOME, GAME_TIMING, RADIUS, RESOURCE, VOLUME, SPRITE_DEPTH, BUILDING, MESSAGE, TEAM, DIRECTION, QUADTREE.

### Constants:
#### `MAP_WIDTH`: 10000
  The width of the game hex-tile map
#### `MAP_HEIGHT`: 10000
  The height of the game hex-tile map
#### `MAX_PLAYERS`: 50
  The maximum number of players that can be in a game at the same time,
#### MAX_NAME_LENGTH: 15

#### `COST`
  Section containing the various costs for building structures.
##### `WALL`: 5
##### `TURRET`: 10
##### `BUILDING_REFUND_MULTIPLIER`: 0.5
  The percent of the cost to build a structure that a player is given back when they deconstruct the structure.

#### `HP`:
  Section containing the various starting Health Points for different entities.
##### `PLAYER`: 100
##### `BASE`: 1000
##### `WALL`: 200
##### `TURRET`: 150

#### `GAME_TIMING`:
  Section containing various constants used for determining various timings. Measured in ms
##### `UPDATE_RATE`: 1000 / 60
  How often the server-side game runs its update loop, updating and sending out its game state.
##### `TIME_LIMIT`: 15 * (60 * 1000)
  How long a game round will last.
##### `END_SCREEN`: 5 * 1000
  How long the Game Over screen will last before it returns to the Main Menu

#### `RADIUS`:
  Section containing the sizes of hit-boxes (actually hit-circles) used for collisions. All hit-boxes are circles defined by their radius.
##### `HEX`: 75
  The radius of a single hexagonal tile. 
##### `RESOURCE`: 15
  The radius of a single resource on the map.
##### `TERRITORY`: 500
  The size of an entire hexagonal chunk of territory (camp/base and its surrounding tiles).
##### `VIEW`: 1500
  The view radius of the player. Approximately 1.5x the size of a 1080p screen.
##### `CAMP_HEXES`: 4,
  
##### PLAYER: 50,
##### BULLET: 15,
##### WALL: 75 * 0.75,
##### TURRET: 75 * 0.75,
##### BASE: 200 * 0.75,
##### CAMP: 75 * 1.5,
##### TURRET_RANGE: 750,

#### RESOURCE: {


##### UPDATE_RATE: 1 * 1000,
##### INITIAL_RESOURCES: 50,
##### MAX_RESOURCES: 150,
##### MAX_RESOURCES_PER_UPDATE: 5,
##### SPAWN_ATTMEPTS_PER_RESOURCE: 5,
##### RESOURCE_ID: [0, 1, 2],
##### RESOURCE_RARITY: [0.6, 0.3, 0.1],
##### `RANDOM_LOOP_LIMIT`: 10,
  The maximum number of times the server will try to find a place to spawn a new resource before moving on.

##### RESOURCE_NAME: {
###### 0: 'SMALL',
###### 1: 'MEDIUM',
###### 2: 'LARGE',

##### DROP_AMOUNT: {
###### SMALL: 1,
###### MEDIUM: 2,
###### LARGE: 5,

#### INCOME:
##### UPDATE_RATE: 5 * 1000,
##### INCOME_PER_CAMP: 1,

##### VOLUME:
###### BG_MUSIC: 0.03,
###### MENU_MUSIC: 0.01,
###### PLAYER_VOLUME: 0.012,

##### SPRITE_DEPTH: {
###### TERRITORY: 0,
###### CAMP: 1,
###### CAMP_RING: 3,
###### BASE: 4,
###### WALL: 4,
###### TURRET_BASE: 4,
###### TURRET_GUN: 7,
###### PLAYER: 6,
###### PLAYER_DEATH: 4,
###### BULLET: 5,
###### RESOURCE: 2,

	BUILDING: {
###### OUT_OF_BOUNDS: 'OUT_OF_BOUNDS',
###### NONE: 'NONE',
###### WALL: 'WALL',
###### TURRET: 'TURRET',
###### CAMP: 'CAMP',
###### BASE: 'BASE',
###### BOUNDARY: 'BOUNDARY',

	MESSAGE: {
###### JOIN_GAME: 'JOIN_GAME',
###### JOIN_GAME_SUCCESS: 'JOIN_GAME_SUCCESS',
###### JOIN_GAME_FAIL: 'JOIN_GAME_FAIL',
###### LEAVE_GAME: 'LEAVE_GAME',
###### ASK_GAME_LIST: 'ASK_GAME_LIST',
###### GIVE_GAME_LIST: 'GIVE_GAME_LIST',
###### START_GAME: 'START_GAME',
###### GAME_UPDATE: 'GAME_UPDATE',
###### GAME_END: 'GAME_END',
###### MOVEMENT: 'MOVEMENT',
###### BUILD_STRUCTURE: 'BUILD_STRUCTURE',
###### DEMOLISH_STRUCTURE: 'DEMOLISH_STRUCTURE',
###### SHOOT: 'SHOOT',
###### ROTATE: 'ROTATE',
###### RESPAWN: 'RESPAWN',
###### INITIALIZE: 'INITIALIZE',
###### UPDATE_NAME: 'NEW NAME',


#### `TEAM_COUNT`: 2,
  The number of teams in a match of the game. Many systems of the game were designed to be flexible and support different number of teams, but currently some systems only support two teams, so additional work will be necessary if you wish to change this.
	TEAM: {
###### NONE: -1,
###### RED: 0,
###### BLUE: 1,
	},

	DIRECTION: {
		E: 0,
		NE: 0.25 * Math.PI,
		N: 0.5 * Math.PI,
		NW: 0.75 * Math.PI,
		W: Math.PI,
		SW: 1.25 * Math.PI,
		S: 1.5 * Math.PI,
		SE: 1.75 * Math.PI,
		INVALID: 10,
