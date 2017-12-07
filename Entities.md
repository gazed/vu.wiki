
An [entity](https://godoc.org/github.com/gazed/vu#Ent) is used to group and
control a set of client functionality. Most anything, like [Models](Models),
[Parts](Parts), and [Scenes](Scenes), created by your vu engine client
code is grouped within an entity.

[Eng.AddScene](https://godoc.org/github.com/gazed/vu#Eng) is the starting point.
It creates a [Scene](Scenes), A Camera, and a root [Part](Parts) and returns an
entity, best called a Scene entity. A Scene entity can be added to,
for example the [AddSky](https://godoc.org/github.com/gazed/vu#Ent.AddSky)
method adds a sky dome to a Scene entity.

A Part, representing a location and an orientation, is the most common entity and
is created using the [AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart)
method from either a Scene entity (which has a root Part) or another Part entity.
A Part entity can be associated with additional functionality using `Ent.Make*`
methods:
```go
func (e *Ent) MakeActor(shader, actor string) *Ent
func (e *Ent) MakeBody(b Body) *Ent
func (e *Ent) MakeEffect(shader, texture string) *Ent
func (e *Ent) MakeLabel(shader, font string) *Ent
func (e *Ent) MakeLight() *Ent
func (e *Ent) MakeModel(shader string, attrs ...string) *Ent
```
The `Ent.Make*` methods add extra functionality to the original Part, returning
the same entity. Some common Part entity combinations are:
* A Part by itself.
* A Part with a Model.
* A Part with a Model and a Body.
* A Part with an Actor.
* A Part with an Actor and a Body.
* A Part with a Label.
* A Part with a Light.

It is your responsiblity to track and control the entities created with `AddScene`
and `AddPart`. Entity methods expect functionality, as per their documentation,
and will log an error if the functionality does not exist. For example some entity
methods like [Exists](https://godoc.org/github.com/gazed/vu#Ent.Exists) work for
any entity. Other methods like [Cam](https://godoc.org/github.com/gazed/vu#Ent.Cam)
only work for a Scene entity. Both Scene and Part entities respond to the
[AddPart](https://godoc.org/github.com/gazed/vu#Ent.AddPart) method.
