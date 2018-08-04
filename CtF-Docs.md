## Properties

### `.RAM`
> array of data, messages received will be pushed into this array  
Type: **Array**

### `.a`
> angle of the current facing direction  
Type: **number**

### `.acceleration`
> acceleration of self in _px/f^2  

Type: **constant number**

### `.alignment`
> the team this Entity is on  
Type: **number**

### `.alive`
> returns whether if this Entity is alive or not (returns null if liberated, but not in friendly territory yet)  
Type: **boolean**

### `.cd`
> the time (cool down) before moving again in _f_  
Type: **number**

### `.discriminator`
> the unique ID of this Entity  
Type: **constant number**

### `.fC`
> discriminator of the flag that was stolen by this Entity **this simply refers to the flaghouse you took the flag from**  
Type: **number**

### `.fatigue`
> the fatigue that this Entity has, this builds up over time and will be subtracted from `.max` to create the (new) upper limit of the stamina one has.  
Type: **number**

### `.flag`
> returns if this Entity is a flaghouse (returns null if flag has been stolen) **(flaghouse-only)**  
Type: **boolean**

### `.fov`
> field of view in _degrees_ (affects what you can see from using `.look()`)  
Type: **constant number**

### `.hasFlag`
> returns whether this Entity possesses a flag  
Type: **boolean**

### `.lookCD`
> the cool down before `.look()` can be used again in _f_  
Type: **number**

### `.max`
> base maximum stamina  
Type: **constant number**

### `.msgCD`
> the cool down before `.send()` can be used again in _f_  
Type: **number**

### `.regen`
> the amount of stamina being regenerated per frame (increases over time if you are not moving)  
Type: **number**

### `.restart`
> threshold `.cd` must reach in order for this Entity to become active again in _f_  
Typtant number**

### `.safe`
> returns whether this Entity is in friendly territory  
Type: **boolean**

### `.stamina`
> the current stamina of this Entity, recharges over time, only when not in motion, up to a maximum of `(this.max - this.fatigue)`. Stamina is required to make movements. (without it, you will be forced to rest until you can move again)  
Type: **number**

### `.tA`
> the target angle that this Entity will turn to  
Type: **number**

### `.temp`
> an array containing messages this Entity will send  
Type: **Array**

### `.topSpeed`
> maximum speed of this Entity in _px/f_  
Type: **number**

### `.v`
> current speed of this Entity in _px/f_  
Type: **number**

### `._v`
> speed this Entity will attempt to reach in _px/f_  
Type: **number**

### `.x`
> the x-position of this Entity in _px_  
Type: **number**

### `.y`
> the y-position of this Entity in _px_  
Type: **number**

## Methods

### `.look()`
> returns an array of spotted entities  
Type: **Array<a, dist, alignment, isFlag, hasFlag, friendly>**

### `.send(msg, vol)`
> sends the message `msg` to nearby entities  
the range of the message is determined by `vol`  
louder messages cause a longer cooldown  

### `.wait(frames)`
> suspends self for `frames` f. During suspension, you cannot move, but you will still be able to run your algorithm and recover stamina.  

### `.turn(angle)`
> turns `angle` degrees  

### `.turnTo(angle)`
> turns to `angle` degrees  

### `.setSpeed(velocity)`
> sets `._v` to `velocity`  