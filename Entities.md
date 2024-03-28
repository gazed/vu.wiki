
An [entity](https://godoc.org/github.com/gazed/vu#Entity) is used to group and
control a set of client created resources. Anything, like [Scenes](Scenes) and
[Models](Models), created by your vu 3D application is considered an entity.

[`Eng.AddScene`](https://godoc.org/github.com/gazed/vu#Engine) is the starting point.
It creates a [Scene](Scenes), A Camera, a hidden root and returns an entity.

[`Eng.AddModel`](https://godoc.org/github.com/gazed/vu#Engine) adds a renderable
entity to a scene or to another model. The entity can be positioned and rotated as needed.

It is applications responsiblity to track and control the created entities.
Entity methods expect functionality, as per their documentation,
and will log an error if the functionality does not exist. For example some entity
methods like [`Entity.Exists`](https://godoc.org/github.com/gazed/vu#Entity.Exists) work for
any entity. Other methods like [`Entity.Cam`](https://godoc.org/github.com/gazed/vu#Entity.Cam)
only work for a Scene entity.
