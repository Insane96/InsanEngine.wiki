All the references to the Game namespace

##[Methods List](#methods)
| Method | Description |
| --- | --- |
| [AddGameObject(gameObject)](#addgameobjectgameobject) | Adds any type of Game Object to the game|
| [RemoveGameObject(gameObject)](#removegameobjectgameobject) | Removes a Game Object from the game |
| [GetTexture(name)](#gettexturename) | Used to retrieve a texture by name |

##[Attributes List](#attributes)
| Attribute | Description |
| --- | --- |
| [deltaTime](#deltatime) | Used to know the time passed from the last frame |
| [timeScale](#timescale) | Used to change the speed of deltaTime | 
| [volume](#volume) | Used to Globally change the audios' volume |
| [paused](#paused) | Used to pause the game |

#Methods
###AddGameObject(gameObject)  
####Arguments
`gameObject`: the Game Object to add to the game  
####Informations  
Used to add any type of Game Object into the game. The Game Object can be removed with `RemoveGameObject(gameObject)`

###RemoveGameObject(gameObject)  
####Arguments
`gameObject`: the Game Object to remove from the game  
####Informations  
Used to remove a Game Object from the game.

###GetTexture(name)  
####Arguments
`name`: the name of the Texture to be returned  
####Informations  
Used to retrieve a Texture that was added using the `Texture(url, name)` constructor.
####Returns
The Texture, if found.

#Attributes
###deltaTime  
Returns the time passes from the last frame. The value is measured in seconds.

###timeScale
Used to speed up or down the `deltaTime`. The result of `deltaTime` will be `deltaTime * timeScale`, so higher timeScale values will speed up the game and smaller viceversa.

###volume
Used to change the global volume.

###paused
Gets or sets the pause state of the game. In paused state, the game will not call the `Update()` method of the Game Objects